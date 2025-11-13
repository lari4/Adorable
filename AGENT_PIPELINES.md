# Agent Pipelines Documentation

Этот документ описывает все пайплайны работы AI агента в приложении Adorable. Каждый пайплайн включает схему потока данных, описание шагов, используемые промты и передаваемые данные.

---

## 1. Create App Pipeline (Создание Нового Приложения)

**Местоположение:** `src/actions/create-app.ts`

**Назначение:** Полный процесс создания нового приложения от выбора шаблона до первого AI-сгенерированного кода.

**Входные данные:**
- `initialMessage`: строка с описанием приложения от пользователя
- `templateId`: идентификатор выбранного template (например, "nextjs")

**Выходные данные:**
- Объект `app` с информацией о созданном приложении
- Git репозиторий с кодом приложения
- Запущенный AI stream для обработки initial message

### Схема Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CREATE APP PIPELINE                                 │
└─────────────────────────────────────────────────────────────────────────┘

User Input (Landing Page)
    │
    ├─> initialMessage: "Build a dog food marketplace..."
    └─> templateId: "nextjs"
         │
         ▼
┌──────────────────────────────────────────┐
│  1. User Authentication                  │
│     getUser()                            │
└──────────────────────────────────────────┘
         │
         ├─> user.userId
         ├─> user.freestyleIdentity
         │
         ▼
┌──────────────────────────────────────────┐
│  2. Template Validation                  │
│     templates[templateId]                │
└──────────────────────────────────────────┘
         │
         ├─> templates[templateId].repo
         │   (Git URL template репозитория)
         │
         ▼
┌──────────────────────────────────────────┐
│  3. Git Repository Creation              │
│     freestyle.createGitRepository()      │
└──────────────────────────────────────────┘
         │
         ├─> repo.repoId
         │
         ├─> freestyle.grantGitPermission()
         │   (предоставление write доступа)
         │
         └─> freestyle.createGitAccessToken()
             │
             ├─> token.token
             ├─> token.id
             │
             ▼
┌──────────────────────────────────────────┐
│  4. Dev Server Initialization            │
│     freestyle.requestDevServer()         │
└──────────────────────────────────────────┘
         │
         ├─> mcpEphemeralUrl (MCP server URL)
         ├─> fs (FreestyleDevServerFilesystem)
         │
         ▼
┌──────────────────────────────────────────┐
│  5. Database: App Record Creation        │
│     db.insert(appsTable)                 │
└──────────────────────────────────────────┘
         │
         ├─> app.id
         ├─> app.gitRepo = repo.repoId
         ├─> app.name = initialMessage
         │
         ├─> db.insert(appUsers)
         │   - appId
         │   - userId
         │   - permissions: "admin"
         │   - freestyleAccessToken
         │   - freestyleIdentity
         │
         ▼
┌──────────────────────────────────────────┐
│  6. Memory Thread Creation               │
│     memory.createThread()                │
└──────────────────────────────────────────┘
         │
         ├─> threadId: app.id
         ├─> resourceId: app.id
         │
         ▼
┌──────────────────────────────────────────┐
│  7. AI Stream Initialization             │
│     sendMessageWithStreaming()           │
└──────────────────────────────────────────┘
         │
         ├─> builderAgent (Agent)
         ├─> app.id (appId)
         ├─> mcpEphemeralUrl (MCP URL)
         ├─> fs (Filesystem)
         │
         └─> UIMessage:
             {
               id: crypto.randomUUID(),
               parts: [{
                 text: initialMessage,
                 type: "text"
               }],
               role: "user"
             }
                  │
                  ▼
         ┌───────────────────────────────────────┐
         │   AI PROCESSING STARTS                │
         │   (см. Chat Pipeline для деталей)    │
         └───────────────────────────────────────┘
                  │
                  ▼
         Return app object
```

### Детальное Описание Шагов

#### Шаг 1: User Authentication
```typescript
const user = await getUser();
```
**Выход:**
- `user.userId` - ID пользователя
- `user.freestyleIdentity` - Freestyle identity для git операций

---

#### Шаг 2: Template Validation
```typescript
if (!templates[templateId]) {
  throw new Error(`Template ${templateId} not found`);
}
```
**Проверка:** Существует ли выбранный template

**Доступные templates:**
- Определены в `src/lib/templates.ts`
- Каждый template содержит `repo` URL и другую метаинформацию

---

#### Шаг 3: Git Repository Creation
```typescript
const repo = await freestyle.createGitRepository({
  name: "Unnamed App",
  public: true,
  source: {
    type: "git",
    url: templates[templateId].repo,
  },
});

await freestyle.grantGitPermission({
  identityId: user.freestyleIdentity,
  repoId: repo.repoId,
  permission: "write",
});

const token = await freestyle.createGitAccessToken({
  identityId: user.freestyleIdentity,
});
```

**Действия:**
1. Создание нового git репозитория из template
2. Предоставление write доступа пользователю
3. Генерация access token для git операций

**Выход:**
- `repo.repoId` - ID созданного репозитория
- `token.token` - Access token
- `token.id` - Token ID

---

#### Шаг 4: Dev Server Initialization
```typescript
const { mcpEphemeralUrl, fs } = await freestyle.requestDevServer({
  repoId: repo.repoId,
});
```

**Действие:** Запуск dev server для работы с кодом

**Выход:**
- `mcpEphemeralUrl` - URL MCP (Model Context Protocol) сервера
- `fs` - FreestyleDevServerFilesystem instance для файловых операций

**MCP Server предоставляет:**
- Инструменты для чтения/записи файлов
- Инструменты для выполнения команд (npm, git, и т.д.)
- Инструменты для работы с dev server

---

#### Шаг 5: Database App Record Creation
```typescript
const app = await db.transaction(async (tx) => {
  const appInsertion = await tx
    .insert(appsTable)
    .values({
      gitRepo: repo.repoId,
      name: initialMessage,
    })
    .returning();

  await tx
    .insert(appUsers)
    .values({
      appId: appInsertion[0].id,
      userId: user.userId,
      permissions: "admin",
      freestyleAccessToken: token.token,
      freestyleAccessTokenId: token.id,
      freestyleIdentity: user.freestyleIdentity,
    });

  return appInsertion[0];
});
```

**Действие:** Создание записей в БД в транзакции

**Таблицы:**
1. `appsTable` - основная информация о приложении
2. `appUsers` - связь пользователей с приложением и их permissions

**Выход:**
- `app.id` - уникальный ID приложения (используется как threadId)
- `app.gitRepo` - ссылка на git репозиторий
- `app.name` - название приложения (initial message)

---

#### Шаг 6: Memory Thread Creation
```typescript
await memory.createThread({
  threadId: app.id,
  resourceId: app.id,
});
```

**Действие:** Создание memory thread для хранения истории диалога

**Назначение:**
- Хранение всех сообщений пользователя и AI
- Контекст для будущих запросов
- Векторные embeddings для семантического поиска (если включено)

**Конфигурация memory:**
- Тип: PostgreSQL + PgVector
- lastMessages: 1000
- semanticRecall: false

---

#### Шаг 7: AI Stream Initialization
```typescript
await sendMessageWithStreaming(builderAgent, app.id, mcpEphemeralUrl, fs, {
  id: crypto.randomUUID(),
  parts: [{ text: initialMessage, type: "text" }],
  role: "user",
});
```

**Действие:** Отправка initial message к AI агенту

**Передаваемые данные:**
- `builderAgent` - настроенный AI агент с SYSTEM_MESSAGE
- `app.id` - ID приложения (используется как threadId и resourceId)
- `mcpEphemeralUrl` - URL MCP сервера для инструментов
- `fs` - Filesystem для morph tool
- `UIMessage` - пользовательское сообщение

**Что происходит далее:**
- Агент получает `SYSTEM_MESSAGE` как инструкции
- Агент получает доступ к tools (update_todo_list, edit_file, MCP tools)
- Начинается обработка запроса (см. Chat Pipeline)

---

### Используемые Промты в Pipeline

#### 1. SYSTEM_MESSAGE (автоматически)
```
"You are an AI app builder. Create and modify apps as the user requests.

The first thing you should always do when creating a new app is change
the home page to a placeholder..."
```
**Источник:** `src/lib/system.ts`
**Когда применяется:** Автоматически при каждом вызове builderAgent

#### 2. Initial User Message
```
initialMessage: "Build a dog food marketplace where users can browse..."
```
**Источник:** Ввод пользователя на landing page
**Формат:** UIMessage с role="user"

---

### Конфигурация Стриминга

```typescript
{
  threadId: app.id,
  resourceId: app.id,
  maxSteps: 100,
  maxRetries: 0,
  maxOutputTokens: 64000,
  onChunk: () => { /* keep-alive updates */ },
  onStepFinish: (step) => { /* abort handling */ },
  onError: (error) => { /* cleanup */ },
  onFinish: () => { /* cleanup */ },
  abortSignal: controller.signal
}
```

---

### Performance Metrics (из кода)

```
console.time/timeEnd маркеры:
- "get user": аутентификация
- "git": создание репозитория + permissions + token
- "dev server": инициализация dev server
- "database: create app": создание записей в БД
- "mastra: create thread": создание memory thread
- "send initial message": отправка сообщения к AI
```

---

### Ошибки и Edge Cases

**Возможные ошибки:**
1. Template не найден - throw Error
2. User не аутентифицирован - getUser() провалится
3. Git операции провалились - freestyle API error
4. Database transaction провалилась - rollback
5. MCP server недоступен - error в sendMessageWithStreaming

**Обработка:**
- Транзакции БД автоматически rollback при ошибке
- Git репозиторий может остаться orphaned при ошибке после создания
- Memory thread может остаться пустым при ошибке

---

## 2. Chat Pipeline (Обработка Сообщений Пользователя)

**Местоположение:** `src/app/api/chat/route.ts`

**Назначение:** Обработка новых сообщений пользователя в существующем приложении. Этот pipeline используется для всех последующих взаимодействий после создания приложения.

**Входные данные:**
- HTTP POST запрос с массивом `messages: UIMessage[]`
- Header с `appId`

**Выходные данные:**
- HTTP Response со streaming AI ответом

### Схема Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CHAT PIPELINE                                    │
└─────────────────────────────────────────────────────────────────────────┘

User sends message via Chat UI
    │
    ├─> messages: UIMessage[]
    └─> appId (from headers)
         │
         ▼
┌──────────────────────────────────────────┐
│  1. Extract App ID from Headers          │
│     getAppIdFromHeaders(req)             │
└──────────────────────────────────────────┘
         │
         ├─> appId: string
         │
         ▼
┌──────────────────────────────────────────┐
│  2. Validate App ID                      │
│     if (!appId) return 400               │
└──────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│  3. Get App from Database                │
│     getApp(appId)                        │
└──────────────────────────────────────────┘
         │
         ├─> app.info.gitRepo
         │   if (!app) return 404
         │
         ▼
┌──────────────────────────────────────────┐
│  4. Check for Running Stream             │
│     isStreamRunning(appId)               │
└──────────────────────────────────────────┘
         │
         ├─ YES ─> stopStream(appId)
         │          │
         │          └─> waitForStreamToStop(appId)
         │               │
         │               ├─ Stopped: Continue
         │               └─ Timeout: return 429
         │
         ├─ NO ──> Continue
         │
         ▼
┌──────────────────────────────────────────┐
│  5. Parse Request Body                   │
│     req.json()                           │
└──────────────────────────────────────────┘
         │
         ├─> messages: UIMessage[]
         │
         ▼
┌──────────────────────────────────────────┐
│  6. Request Dev Server                   │
│     freestyle.requestDevServer()         │
└──────────────────────────────────────────┘
         │
         ├─> mcpEphemeralUrl
         ├─> fs (FreestyleDevServerFilesystem)
         │
         ▼
┌──────────────────────────────────────────┐
│  7. Send Message with Streaming          │
│     sendMessageWithStreaming()           │
└──────────────────────────────────────────┘
         │
         ├─> builderAgent
         ├─> appId
         ├─> mcpEphemeralUrl
         ├─> fs
         └─> messages.at(-1) (последнее сообщение)
              │
              ▼
     ┌────────────────────────────────────┐
     │  AI AGENT EXECUTION                │
     │  (см. AI Agent Execution Pipeline) │
     └────────────────────────────────────┘
              │
              ▼
┌──────────────────────────────────────────┐
│  8. Return Streaming Response            │
│     resumableStream.response()           │
└──────────────────────────────────────────┘
         │
         └─> HTTP Response (SSE stream)
              └─> Client receives AI response
```

### Детальное Описание Шагов

#### Шаг 1-2: Extract & Validate App ID
```typescript
const appId = getAppIdFromHeaders(req);

if (!appId) {
  return new Response("Missing App Id header", { status: 400 });
}
```

**Назначение:** Получить ID приложения из headers запроса

**Ошибки:**
- 400 Bad Request если appId отсутствует

---

#### Шаг 3: Get App from Database
```typescript
const app = await getApp(appId);
if (!app) {
  return new Response("App not found", { status: 404 });
}
```

**Назначение:** Проверить существование приложения и получить его данные

**Выход:**
- `app.info.gitRepo` - ID git репозитория

**Ошибки:**
- 404 Not Found если приложение не существует

---

#### Шаг 4: Stream Concurrency Control
```typescript
if (await isStreamRunning(appId)) {
  console.log("Stopping previous stream for appId:", appId);
  await stopStream(appId);

  const stopped = await waitForStreamToStop(appId);
  if (!stopped) {
    await clearStreamState(appId);
    return new Response(
      "Previous stream is still shutting down, please try again",
      { status: 429 }
    );
  }
}
```

**Назначение:** Предотвратить множественные одновременные streams для одного app

**Механизм:**
1. Проверить Redis ключ `app:${appId}:stream-state`
2. Если stream запущен:
   - Отправить abort event через Redis pub/sub
   - Ждать до 60 секунд пока stream остановится
   - Если timeout - вернуть 429 Too Many Requests

**Ошибки:**
- 429 Too Many Requests если предыдущий stream не может остановиться

---

#### Шаг 5: Parse Request Body
```typescript
const { messages }: { messages: UIMessage[] } = await req.json();
```

**Формат UIMessage:**
```typescript
{
  id: string;
  parts: Array<{
    type: "text" | "image" | ...;
    text?: string;
    // ... other fields
  }>;
  role: "user" | "assistant" | "system";
}
```

**Используется:** Только последнее сообщение `messages.at(-1)`

---

#### Шаг 6: Request Dev Server
```typescript
const { mcpEphemeralUrl, fs } = await freestyle.requestDevServer({
  repoId: app.info.gitRepo,
});
```

**Назначение:** Получить доступ к dev server для работы с кодом

**Выход:**
- `mcpEphemeralUrl` - ephemeral URL MCP сервера (временный)
- `fs` - Filesystem API для morph tool

---

#### Шаг 7: Send Message with Streaming
```typescript
const resumableStream = await sendMessageWithStreaming(
  builderAgent,
  appId,
  mcpEphemeralUrl,
  fs,
  messages.at(-1)!
);
```

**Передаваемые компоненты:**

1. **builderAgent:**
   - Модель: claude-3-7-sonnet-20250219
   - Instructions: SYSTEM_MESSAGE
   - Tools: update_todo_list
   - Memory: PostgreSQL + PgVector

2. **appId:**
   - Используется как threadId и resourceId
   - Ключ для хранения stream state в Redis

3. **mcpEphemeralUrl:**
   - URL для подключения к MCP серверу
   - Предоставляет динамические toolsets

4. **fs:**
   - FreestyleDevServerFilesystem instance
   - Используется morph tool для редактирования файлов

5. **message (последнее сообщение):**
   ```typescript
   {
     id: crypto.randomUUID(),
     parts: [{ type: "text", text: "Add a dark mode toggle" }],
     role: "user"
   }
   ```

**Что происходит внутри:**
- Создание MCP Client
- Загрузка MCP toolsets
- Сохранение user message в memory
- Запуск agent.stream() (см. AI Agent Execution Pipeline)
- Создание resumable stream
- Setup abort callback через Redis pub/sub

---

#### Шаг 8: Return Streaming Response
```typescript
return resumableStream.response();
```

**Формат Response:**
```typescript
new Response(resumableStream, {
  headers: {
    "content-type": "text/event-stream",
    "cache-control": "no-cache",
    "connection": "keep-alive",
    "x-vercel-ai-ui-message-stream": "v1",
    "x-accel-buffering": "no",
  },
  status: 200,
});
```

**Тип:** Server-Sent Events (SSE) stream

**Содержимое:**
- AI текстовые ответы
- Tool calls и results
- Metadata (finish reason, usage, и т.д.)

---

### Stream Lifecycle Management

#### Redis State Management
```typescript
// При создании stream
await redisPublisher.set(`app:${appId}:stream-state`, "running", { EX: 15 });

// Keep-alive каждые 5 секунд
if (Date.now() - lastKeepAlive > 5000) {
  await updateKeepAlive(appId);
}

// При завершении
await redisPublisher.del(`app:${appId}:stream-state`);
```

**TTL:** 15 секунд (обновляется каждые 5 секунд)

**Назначение:**
- Отслеживание активных streams
- Предотвращение race conditions
- Automatic cleanup при crashes

---

#### Abort Mechanism
```typescript
// Publishing abort event
await redisPublisher.publish(
  `events:${appId}`,
  JSON.stringify({ type: "abort-stream" })
);

// Subscribing to abort events
redis.subscribe(`events:${appId}`, (event) => {
  const data = JSON.parse(event);
  if (data.type === "abort-stream") {
    resumableStream?.cancel();
  }
});
```

**Механизм:**
- Redis pub/sub для real-time communication
- Controller.abort() для прерывания HTTP request
- Сохранение unsaved messages перед abort

---

### Используемые Промты

#### 1. SYSTEM_MESSAGE
```
"You are an AI app builder..."
```
**Применяется:** Автоматически при каждом вызове builderAgent

#### 2. User Message (Latest)
```
messages.at(-1).parts[0].text
```
**Пример:** "Add a dark mode toggle to the settings page"

#### 3. Memory Context
Автоматически загружается из PostgreSQL:
- Последние 1000 сообщений из thread
- История предыдущих взаимодействий
- Контекст для coherent conversation

---

### Client-Side Integration

**Component:** `src/components/chat.tsx` использует `useChatSafe` hook

```typescript
const chat = useChatSafe({
  id: appId,
  api: "/api/chat",
  headers: { "x-app-id": appId },
  resume: true, // автоматический resume при перезагрузке
  onFinish: () => {
    // cleanup
  }
});
```

**Features:**
- Автоматический resume существующих streams
- Предотвращение duplicate streams в dev mode
- Cleanup при unmount

---

### Error Handling

**Возможные ошибки:**

1. **400 Bad Request:** appId отсутствует
2. **404 Not Found:** приложение не найдено
3. **429 Too Many Requests:** предыдущий stream не может остановиться
4. **500 Internal Server Error:**
   - MCP server недоступен
   - Database connection failed
   - Agent execution error

**Recovery:**
- Автоматический retry на клиенте для network errors
- Manual retry для 429 errors
- Сохранение unsaved messages при errors

---

### Performance Considerations

**Optimization:**
- Resumable streams для поддержки reconnection
- Redis TTL для automatic cleanup
- Ephemeral MCP URLs для лучшей изоляции
- Keep-alive каждые 5 секунд вместо каждого chunk

**Scalability:**
- Один stream на приложение в момент времени
- MCP сервер может обрабатывать множественные apps
- PostgreSQL memory может масштабироваться

---

## 3. AI Agent Execution Pipeline (Внутренняя Работа Агента)

**Местоположение:** `src/lib/internal/ai-service.ts`, `src/lib/internal/stream-manager.ts`

**Назначение:** Детальный процесс выполнения AI агента от получения сообщения до генерации ответа с использованием инструментов.

**Входные данные:**
- `agent`: BuilderAgent instance
- `appId`: ID приложения (threadId/resourceId)
- `mcpUrl`: URL MCP сервера
- `fs`: FreestyleDevServerFilesystem
- `message`: UIMessage от пользователя

**Выходные данные:**
- Streaming AI response с tool calls и результатами

### Схема Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   AI AGENT EXECUTION PIPELINE                            │
└─────────────────────────────────────────────────────────────────────────┘

sendMessageWithStreaming() called
    │
    ├─> agent: builderAgent
    ├─> appId
    ├─> mcpUrl
    ├─> fs
    └─> message: UIMessage
         │
         ▼
┌──────────────────────────────────────────┐
│  1. Setup Abort Controller               │
│     new AbortController()                │
└──────────────────────────────────────────┘
         │
         ├─> controller.signal
         │
         ▼
┌──────────────────────────────────────────┐
│  2. Setup Abort Callback (Redis)         │
│     redis.subscribe(`events:${appId}`)   │
└──────────────────────────────────────────┘
         │
         └─> shouldAbort flag
              │
              ▼
┌──────────────────────────────────────────┐
│  3. Call AIService.sendMessage()         │
└──────────────────────────────────────────┘
         │
         ▼
    ┌────────────────────────────────────┐
    │  3.1. Create MCP Client            │
    │       new MCPClient({ servers })   │
    └────────────────────────────────────┘
         │
         ├─> servers: { dev_server: { url: mcpUrl } }
         │
         ▼
    ┌────────────────────────────────────┐
    │  3.2. Get MCP Toolsets             │
    │       mcp.getToolsets()            │
    └────────────────────────────────────┘
         │
         ├─> freestyleToolsets:
         │   {
         │     freestyle__git: { ... },
         │     freestyle__npm: { ... },
         │     freestyle__fs: { read_file, write_file, ... },
         │     freestyle__exec: { ... }
         │   }
         │
         ▼
    ┌────────────────────────────────────┐
    │  3.3. Save User Message to Memory  │
    │       memory.saveMessages()        │
    └────────────────────────────────────┘
         │
         └─> Сохранение в PostgreSQL:
             {
               content: message.parts,
               role: "user",
               threadId: appId,
               resourceId: appId,
               createdAt: new Date()
             }
              │
              ▼
    ┌────────────────────────────────────┐
    │  3.4. Create MessageList           │
    │       new MessageList()            │
    └────────────────────────────────────┘
         │
         ├─> resourceId: appId
         ├─> threadId: appId
         │
         ▼
    ┌────────────────────────────────────┐
    │  3.5. Start Agent Stream           │
    │       agent.stream()               │
    └────────────────────────────────────┘
         │
         ├─> Configuration:
         │   {
         │     threadId: appId,
         │     resourceId: appId,
         │     maxSteps: 100,
         │     maxRetries: 0,
         │     maxOutputTokens: 64000,
         │     toolsets: { morph, ...freestyleToolsets },
         │     onChunk: () => {...},
         │     onStepFinish: (step) => {...},
         │     onError: (error) => {...},
         │     onFinish: () => {...},
         │     abortSignal: controller.signal
         │   }
         │
         └─> Agent начинает обработку
              │
              ▼
         ┌─────────────────────────────────────┐
         │  AGENT PROCESSING LOOP              │
         │  (до maxSteps=100 или завершения)   │
         └─────────────────────────────────────┘
              │
              ▼
      ┌──────────────────────────────────────┐
      │  Step 1: Load Memory Context         │
      │  agent.getMemory()                   │
      └──────────────────────────────────────┘
              │
              ├─> Загрузка из PostgreSQL:
              │   - Последние 1000 сообщений
              │   - threadId: appId
              │   - Сортировка по createdAt
              │
              ▼
      ┌──────────────────────────────────────┐
      │  Step 2: Prepare Prompt              │
      │  Combine: SYSTEM_MESSAGE + Memory    │
      │           + Current User Message     │
      └──────────────────────────────────────┘
              │
              ├─> Full Prompt:
              │   [
              │     { role: "system", content: SYSTEM_MESSAGE },
              │     { role: "user", content: "Build a marketplace..." },
              │     { role: "assistant", content: "I'll help..." },
              │     ...
              │     { role: "user", content: <current message> }
              │   ]
              │
              ▼
      ┌──────────────────────────────────────┐
      │  Step 3: Send to Claude API          │
      │  anthropic.messages.stream()         │
      └──────────────────────────────────────┘
              │
              ├─> Model: claude-3-7-sonnet-20250219
              ├─> Messages: полный контекст
              ├─> Tools: все доступные инструменты
              ├─> Max Tokens: 64000
              │
              ▼
      ┌──────────────────────────────────────┐
      │  Step 4: Claude Processes Request    │
      └──────────────────────────────────────┘
              │
              ├─ Thinking (internal)
              ├─ Deciding on actions
              └─ Generating response
                   │
                   ▼
            ┌─────────────┬─────────────┐
            │             │             │
            ▼             ▼             ▼
      Text Response   Tool Call    Finish
            │             │             │
            │             │             └──> onFinish()
            │             │                   └─> Save messages
            │             │                   └─> Disconnect MCP
            │             │                   └─> Return stream
            │             │
            │             ▼
            │   ┌────────────────────────────┐
            │   │  TOOL EXECUTION            │
            │   │  (см. Tool Execution       │
            │   │   Pipeline)                │
            │   └────────────────────────────┘
            │             │
            │             └─> Tool Result
            │                  │
            ▼                  ▼
      ┌─────────────────────────────────────┐
      │  Step 5: Stream Chunk Processing    │
      │  onChunk() callback                 │
      └─────────────────────────────────────┘
            │
            ├─> Update keep-alive (every 5s)
            ├─> Stream to client
            │
            ▼
      ┌─────────────────────────────────────┐
      │  Step 6: After Each Step             │
      │  onStepFinish() callback            │
      └─────────────────────────────────────┘
            │
            ├─> messageList.add(messages)
            ├─> Check shouldAbort flag
            │   └─ if true:
            │       ├─> controller.abort()
            │       ├─> Save unsaved messages
            │       └─> handleStreamLifecycle("error")
            │
            └─> Continue to next step or finish
                 │
                 └──> Loop back to Step 2 if more steps needed
```

### Детальное Описание Компонентов

#### 1. MCP Client Setup
```typescript
const mcp = new MCPClient({
  id: crypto.randomUUID(),
  servers: {
    dev_server: {
      url: new URL(mcpUrl),
    },
  },
});

const freestyleToolsets = await mcp.getToolsets();
```

**MCP (Model Context Protocol):**
- Протокол для предоставления инструментов AI агенту
- Динамическая загрузка toolsets от dev server
- Изоляция через ephemeral URLs

**Freestyle Toolsets включают:**

1. **freestyle__fs (File System):**
   - `read_file`: чтение файлов из репозитория
   - `write_file`: создание/изменение файлов
   - `list_directory`: просмотр содержимого директорий
   - `delete_file`: удаление файлов

2. **freestyle__git:**
   - `git_status`: статус репозитория
   - `git_diff`: просмотр изменений
   - `git_commit`: создание коммитов
   - `git_log`: история коммитов

3. **freestyle__npm:**
   - `npm_install`: установка зависимостей
   - `npm_run`: запуск npm scripts
   - `npm_lint`: проверка линтинга

4. **freestyle__exec:**
   - `execute_command`: выполнение shell команд в dev server

---

#### 2. Toolsets Configuration
```typescript
toolsets: {
  ...(process.env.MORPH_API_KEY
    ? {
        morph: {
          edit_file: morphTool(fs),
        },
      }
    : {}),
  ...freestyleToolsets,
}
```

**Комбинированные Toolsets:**
- **morph:** edit_file (если MORPH_API_KEY установлен)
- **freestyle__*:** все MCP toolsets

**Выбор инструмента:**
Claude сам решает, какой инструмент использовать на основе:
- Описания инструмента (description)
- Текущей задачи
- Контекста разговора

---

#### 3. Memory Context Loading

**Загрузка из PostgreSQL:**
```typescript
const memory = await agent.getMemory();
// Автоматически загружает последние 1000 сообщений
// для threadId = appId
```

**Структура сообщения в памяти:**
```typescript
{
  id: string,
  content: {
    parts: MessagePart[],
    format: number
  },
  role: "user" | "assistant" | "system",
  createdAt: Date,
  threadId: string,
  resourceId: string,
  type: "text"
}
```

**Использование:**
- Поддержка контекста разговора
- Понимание предыдущих действий
- Coherent multi-turn conversation

---

#### 4. Agent Processing Configuration

```typescript
{
  threadId: appId,           // ID треда для memory
  resourceId: appId,         // ID ресурса
  maxSteps: 100,             // Максимум шагов (iterations)
  maxRetries: 0,             // Нет автоматических retry
  maxOutputTokens: 64000,    // Максимум токенов в ответе

  async onChunk() {
    // Вызывается на каждом chunk данных
    // Keep-alive update каждые 5 секунд
  },

  async onStepFinish(step) {
    // Вызывается после каждого шага агента
    // step.response.messages содержит новые сообщения
    messageList.add(step.response.messages, "response");

    // Проверка abort
    if (shouldAbort) {
      controller.abort();
      await saveMessagesToMemory();
    }
  },

  onError: async (error) {
    // Очистка при ошибке
    await mcp.disconnect();
    await handleStreamLifecycle(appId, "error");
  },

  onFinish: async () {
    // Очистка при успешном завершении
    await mcp.disconnect();
    await handleStreamLifecycle(appId, "finish");
  },

  abortSignal: controller.signal
}
```

---

#### 5. Agent Step Cycle

**Один шаг агента включает:**

1. **Подготовка промта:**
   - SYSTEM_MESSAGE + Memory + Current Message

2. **Отправка к Claude:**
   - Модель анализирует запрос
   - Решает, нужны ли tool calls

3. **Генерация ответа:**
   - Текст для пользователя
   - ИЛИ tool call(s)

4. **Выполнение tools (если нужно):**
   - Вызов соответствующих инструментов
   - Получение результатов

5. **Обработка результатов:**
   - Сохранение в messageList
   - Проверка abort signal

6. **Решение о продолжении:**
   - Если task finished → finish
   - Если нужны еще шаги → loop
   - Если достигнут maxSteps → stop

**Типичный сценарий (пример):**

```
Step 1:
  User: "Build a dog food marketplace"
  Agent: [Thinking] → Tool Call: update_todo_list
         Items: ["Create home page", "Add product catalog", ...]

Step 2:
  Tool Result: {} (success)
  Agent: [Thinking] → Tool Call: write_file
         File: /template/app/page.tsx
         Content: <placeholder homepage>

Step 3:
  Tool Result: {} (success)
  Agent: Text Response: "I've created a placeholder homepage..."
         + Tool Call: update_todo_list (mark first item complete)

Step 4:
  Tool Result: {} (success)
  Agent: [Thinking] → Tool Call: write_file
         File: /template/app/products/page.tsx
         Content: <products page>

... (continues until task complete or maxSteps)
```

---

### Используемые Промты в Каждом Шаге

#### System Prompt (каждый шаг)
```
SYSTEM_MESSAGE: "You are an AI app builder..."
```

#### Memory Context (каждый шаг)
```
Последние 1000 сообщений из PostgreSQL
Включая:
- Предыдущие user messages
- Предыдущие assistant responses
- Предыдущие tool calls и results
```

#### Tool Descriptions (при выборе tool)
```
update_todo_list: "Use the update todo list tool to keep track..."
edit_file: "Use this tool to make an edit to an existing file..."
read_file: "Read a file from the repository..."
write_file: "Write a new file to the repository..."
... (все остальные tools)
```

---

### Message Flow Example

**Пример полного цикла:**

```
═══════════════════════════════════════════════════════════════
Iteration 1: Initial Request
═══════════════════════════════════════════════════════════════

→ TO CLAUDE:
  System: "You are an AI app builder..."
  User: "Build a dog food marketplace"

← FROM CLAUDE:
  Thinking: "I need to start by creating a placeholder homepage..."
  Tool Call: update_todo_list({
    items: [
      { description: "Create placeholder homepage", completed: false },
      { description: "Build product catalog UI", completed: false },
      { description: "Add shopping cart", completed: false },
      ...
    ]
  })

→ TOOL EXECUTION:
  Tool: update_todo_list
  Result: {} (success, no return value)

═══════════════════════════════════════════════════════════════
Iteration 2: After Todo Created
═══════════════════════════════════════════════════════════════

→ TO CLAUDE:
  System: "You are an AI app builder..."
  User: "Build a dog food marketplace"
  Assistant: [tool call: update_todo_list]
  Tool Result: {}

← FROM CLAUDE:
  Text: "I'll start building your dog food marketplace..."
  Tool Call: write_file({
    path: "/template/app/page.tsx",
    content: "..." // placeholder homepage code
  })

→ TOOL EXECUTION:
  Tool: freestyle__fs.write_file
  Result: { success: true }

═══════════════════════════════════════════════════════════════
Iteration 3: After Homepage Created
═══════════════════════════════════════════════════════════════

→ TO CLAUDE:
  System: "You are an AI app builder..."
  [Previous context...]
  Tool Result: { success: true }

← FROM CLAUDE:
  Text: "I've created a placeholder homepage. Now I'll..."
  Tool Call: write_file({
    path: "/template/app/products/page.tsx",
    content: "..." // products page code
  })

... и так далее до завершения задачи
```

---

### Performance & Optimization

**Streaming:**
- Chunks отправляются клиенту немедленно
- Нет ожидания полного ответа
- User видит прогресс в real-time

**Keep-Alive:**
- Update каждые 5 секунд вместо каждого chunk
- Снижение нагрузки на Redis
- TTL 15 секунд с автоматическим обновлением

**Abort Handling:**
- Graceful shutdown с сохранением прогресса
- Несохраненные сообщения сохраняются в memory
- Cleanup всех resources (MCP client, streams)

**Memory Optimization:**
- Последние 1000 сообщений (не все)
- Semantic recall отключен для производительности
- Vector embeddings готовы, но не используются

---

*Pipeline создан: 2025-11-13*
