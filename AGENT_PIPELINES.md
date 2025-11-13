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

## 4. Tool Execution Pipeline (Выполнение Инструментов)

**Назначение:** Детальный процесс выполнения инструментов (tools) агентом.

**Типы инструментов:**
1. **Built-in Tools:** update_todo_list
2. **Morph Tool:** edit_file (опциональный)
3. **MCP Tools:** freestyle__* toolsets

### Схема Pipeline для Разных Типов Tools

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    TOOL EXECUTION PIPELINE                               │
└─────────────────────────────────────────────────────────────────────────┘

Claude decides to call a tool
         │
         ▼
┌─────────────────────────────────────────┐
│  1. Tool Call from Claude               │
└─────────────────────────────────────────┘
         │
         ├─> tool_name: "update_todo_list" | "edit_file" | "freestyle__*"
         ├─> tool_input: { ... parameters ... }
         │
         ▼
    ┌────────────┬────────────┬────────────┐
    │            │            │            │
    ▼            ▼            ▼            ▼
 Built-in    Morph Tool   MCP Tools    Unknown
  Tool                                   │
    │            │            │           └──> Error
    │            │            │
    ▼            ▼            ▼
┌────────┐  ┌─────────┐  ┌──────────┐
│ Todo   │  │ Edit    │  │ MCP      │
│ Tool   │  │ File    │  │ Server   │
└────────┘  └─────────┘  └──────────┘
    │            │            │
    └────────────┴────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│  2. Tool Execution                      │
└─────────────────────────────────────────┘
         │
         ├─> Execute with provided parameters
         ├─> Handle errors
         │
         ▼
┌─────────────────────────────────────────┐
│  3. Return Result to Agent              │
└─────────────────────────────────────────┘
         │
         └─> result: { ... }
              │
              ▼
┌─────────────────────────────────────────┐
│  4. Agent Processes Result              │
│     Continues to next step              │
└─────────────────────────────────────────┘
```

### A. Update Todo List Tool

**Промт (description):**
```
"Use the update todo list tool to keep track of the tasks you need to do
to accomplish the user's request. You should update the todo list each time
you complete an item..."
```

**Входные данные:**
```typescript
{
  items: Array<{
    description: string,
    completed: boolean
  }>
}
```

**Пример вызова:**
```typescript
{
  tool_name: "update_todo_list",
  tool_input: {
    items: [
      { description: "Create placeholder homepage", completed: false },
      { description: "Build product catalog", completed: false },
      { description: "Add shopping cart", completed: false }
    ]
  }
}
```

**Execution:**
```typescript
execute: async ({}) => {
  return {}; // No-op, просто для tracking
}
```

**Результат:**
```typescript
{} // Пустой объект, tool не выполняет реальных действий
```

**Назначение:**
- Tracking прогресса для user visibility
- Помогает агенту структурировать работу
- Предоставляет context для последующих шагов

---

### B. Morph Edit File Tool

**Промт (description):**
```
"Use this tool to make an edit to an existing file.

This will be read by a less intelligent model, which will quickly apply
the edit. You should make it clear what the edit is, while also minimizing
the unchanged code you write..."
```

**Входные данные:**
```typescript
{
  target_file: string,         // Путь к файлу
  instructions: string,        // Что делать (1-2 предложения)
  code_edit: string           // Код изменений с маркерами
}
```

**Пример вызова:**
```typescript
{
  tool_name: "edit_file",
  tool_input: {
    target_file: "/template/app/page.tsx",
    instructions: "I'm adding a dark mode toggle button to the header",
    code_edit: `
// ... existing code ...
export default function Home() {
  const [darkMode, setDarkMode] = useState(false);

  return (
    <div className={darkMode ? 'dark' : ''}>
      <button onClick={() => setDarkMode(!darkMode)}>
        Toggle Dark Mode
      </button>
// ... existing code ...
    `
  }
}
```

**Execution Flow:**
```
1. Read target_file через fs.readFile()
   └─> Get original file content

2. Call Morph API:
   POST https://api.morphllm.com/v1/chat/completions
   Model: morph-v3-large
   Prompt:
     <instruction>{instructions}</instruction>
     <code>{original_file_content}</code>
     <update>{code_edit}</update>

3. Morph model processes:
   - Понимает инструкцию
   - Находит места для изменений
   - Применяет изменения
   - Возвращает полный обновленный файл

4. Write result через fs.writeFile()
   └─> Save updated content to target_file
```

**Результат:**
```typescript
{} // Success (или Error если что-то пошло не так)
```

**Ошибки:**
- File not found
- Morph API error
- File write error

**Особенности:**
- Использует менее интеллектуальную, но быструю модель
- Требует четких инструкций от Claude
- Работает с маркерами `// ... existing code ...`

---

### C. MCP Tools (Freestyle Toolsets)

**Динамически загружаемые из MCP сервера**

#### C.1. Freestyle FS Tools

**read_file:**
```typescript
{
  tool_name: "freestyle__fs__read_file",
  tool_input: {
    path: "/template/package.json"
  }
}
```
**Результат:** Содержимое файла

---

**write_file:**
```typescript
{
  tool_name: "freestyle__fs__write_file",
  tool_input: {
    path: "/template/app/products/page.tsx",
    content: "..." // Full file content
  }
}
```
**Результат:** `{ success: true }`

---

**list_directory:**
```typescript
{
  tool_name: "freestyle__fs__list_directory",
  tool_input: {
    path: "/template/app"
  }
}
```
**Результат:** Список файлов и директорий

---

#### C.2. Freestyle Git Tools

**git_status:**
```typescript
{
  tool_name: "freestyle__git__status",
  tool_input: {}
}
```
**Результат:** Git status output

---

**git_commit:**
```typescript
{
  tool_name: "freestyle__git__commit",
  tool_input: {
    message: "Add product catalog page"
  }
}
```
**Результат:** Commit hash и message

---

**git_diff:**
```typescript
{
  tool_name: "freestyle__git__diff",
  tool_input: {
    cached: false  // или true для staged changes
  }
}
```
**Результат:** Diff output

---

#### C.3. Freestyle NPM Tools

**npm_lint:**
```typescript
{
  tool_name: "freestyle__npm__lint",
  tool_input: {}
}
```
**Результат:** Lint output (errors, warnings)

**Особенность:** SYSTEM_MESSAGE рекомендует частое использование

---

**npm_install:**
```typescript
{
  tool_name: "freestyle__npm__install",
  tool_input: {
    packages: ["@radix-ui/react-dialog"]  // optional
  }
}
```
**Результат:** Install output

---

#### C.4. Freestyle Exec Tools

**execute_command:**
```typescript
{
  tool_name: "freestyle__exec__execute",
  tool_input: {
    command: "curl http://localhost:3000",
    timeout: 5000
  }
}
```
**Результат:** Command output

**Использование из SYSTEM_MESSAGE:**
```
"Before you ever ask the user to try something, try curling the page
yourself to ensure it's not just an error page."
```

---

### Tool Selection Logic

**Как Claude выбирает инструмент:**

1. **Анализ задачи:**
   - Что нужно сделать?
   - Какие файлы затронуты?
   - Нужно ли читать существующий код?

2. **Выбор на основе описания:**
   - edit_file: для точечных изменений существующих файлов
   - write_file: для создания новых файлов или полной перезаписи
   - read_file: для чтения перед изменением
   - git_commit: после завершения задачи (из SYSTEM_MESSAGE)
   - npm_lint: часто для проверки ошибок (из SYSTEM_MESSAGE)

3. **Множественные вызовы:**
   Claude может вызвать несколько tools в одном шаге:
   ```
   1. read_file (понять структуру)
   2. edit_file (внести изменения)
   3. update_todo_list (обновить прогресс)
   ```

---

### Error Handling в Tools

**Tool Errors возвращаются к Claude:**
```typescript
{
  error: "File not found: /template/invalid.tsx",
  tool_name: "freestyle__fs__read_file"
}
```

**Claude обрабатывает ошибку:**
- Пробует альтернативный подход
- Сообщает пользователю о проблеме
- Корректирует свой план

**Пример:**
```
Tool Call: read_file("/template/components/Button.tsx")
Tool Error: "File not found"

Claude Response:
"I see the Button component doesn't exist yet. Let me create it..."

Tool Call: write_file("/template/components/Button.tsx", ...)
```

---

## 5. Итоговая Архитектура Всех Пайплайнов

### Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  ADORABLE AI AGENT ARCHITECTURE                          │
└─────────────────────────────────────────────────────────────────────────┘


USER INTERACTION LAYER
══════════════════════════════════════════════════════════════════════════

┌──────────────┐           ┌──────────────┐           ┌──────────────┐
│ Landing Page │──────────>│  Create App  │──────────>│  Chat UI     │
│              │           │   Pipeline   │           │              │
│ - Examples   │           │              │           │ - Messages   │
│ - Input      │           │ 1. Auth      │           │ - Streaming  │
│ - Template   │           │ 2. Git Repo  │           │ - Resume     │
│              │           │ 3. Dev Server│           │              │
└──────────────┘           │ 4. Database  │           └──────────────┘
                           │ 5. Memory    │                  │
                           │ 6. AI Stream │                  │
                           └──────────────┘                  │
                                  │                          │
                                  └──────────┬───────────────┘
                                             ▼

API LAYER
══════════════════════════════════════════════════════════════════════════

                              ┌──────────────────┐
                              │  /api/chat       │
                              │  (POST)          │
                              │                  │
                              │ 1. Validate      │
                              │ 2. Get App       │
                              │ 3. Stop Old      │
                              │    Stream        │
                              │ 4. Dev Server    │
                              │ 5. Send Message  │
                              └──────────────────┘
                                       │
                                       ▼

SERVICE LAYER
══════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────┐
│                     Stream Manager                                       │
│                                                                          │
│  - Abort Controller Setup                                               │
│  - Redis Pub/Sub for Abort Events                                       │
│  - Keep-Alive Management (5s intervals)                                 │
│  - Lifecycle Handlers (start, finish, error)                            │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     AI Service                                           │
│                                                                          │
│  1. Create MCP Client                                                   │
│  2. Load MCP Toolsets                                                   │
│  3. Save User Message to Memory                                         │
│  4. Create MessageList                                                  │
│  5. Start Agent Stream                                                  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼

AGENT LAYER
══════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────┐
│                     BuilderAgent                                         │
│                                                                          │
│  Model: claude-3-7-sonnet-20250219                                      │
│  Instructions: SYSTEM_MESSAGE                                           │
│  Memory: PostgreSQL + PgVector (last 1000 messages)                     │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  AGENT PROCESSING LOOP (max 100 steps)                           │  │
│  │                                                                   │  │
│  │  For each step:                                                  │  │
│  │  1. Load Memory Context                                          │  │
│  │  2. Prepare Full Prompt (System + Memory + Current)              │  │
│  │  3. Send to Claude API                                           │  │
│  │  4. Receive Response (Text and/or Tool Calls)                    │  │
│  │  5. Execute Tools if needed                                      │  │
│  │  6. Process Results                                              │  │
│  │  7. Check if finished or continue                                │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼

TOOLS LAYER
══════════════════════════════════════════════════════════════════════════

┌──────────────┐   ┌──────────────┐   ┌─────────────────────────────────┐
│ Built-in     │   │ Morph        │   │ MCP Toolsets                    │
│ Tools        │   │ Tool         │   │ (Dynamic from Dev Server)       │
│              │   │              │   │                                 │
│ - update_    │   │ - edit_file  │   │ - freestyle__fs                 │
│   todo_list  │   │              │   │   • read_file                   │
│              │   │ Uses:        │   │   • write_file                  │
│              │   │ morph-v3-    │   │   • list_directory              │
│              │   │ large        │   │                                 │
│              │   │              │   │ - freestyle__git                │
│              │   │              │   │   • status, commit, diff        │
│              │   │              │   │                                 │
│              │   │              │   │ - freestyle__npm                │
│              │   │              │   │   • install, run, lint          │
│              │   │              │   │                                 │
│              │   │              │   │ - freestyle__exec               │
│              │   │              │   │   • execute_command             │
└──────────────┘   └──────────────┘   └─────────────────────────────────┘
                            │
                            ▼

INFRASTRUCTURE LAYER
══════════════════════════════════════════════════════════════════════════

┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ PostgreSQL   │  │ Redis        │  │ Freestyle    │  │ Anthropic    │
│              │  │              │  │ Dev Server   │  │ API          │
│ - Apps       │  │ - Stream     │  │              │  │              │
│ - AppUsers   │  │   State      │  │ - MCP Server │  │ - Claude 3.7 │
│ - Messages   │  │ - Pub/Sub    │  │ - Git Repo   │  │   Sonnet     │
│ - Threads    │  │ - Keep-Alive │  │ - Filesystem │  │              │
│ - Vectors    │  │              │  │              │  │              │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘


PROMPTS FLOW THROUGH SYSTEM
══════════════════════════════════════════════════════════════════════════

User Input Example Prompts (Landing Page)
    ↓
User Message (Chat UI)
    ↓
SYSTEM_MESSAGE (automatically added)
    ↓
Memory Context (loaded from PostgreSQL)
    ↓
Combined Prompt → Claude API
    ↓
Tool Descriptions (when selecting tools)
    ↓
Tool Results
    ↓
Next Iteration Prompt (with tool results)
    ↓
... Loop continues ...
    ↓
Final Response → User


DATA FLOW SUMMARY
══════════════════════════════════════════════════════════════════════════

1. User Input → Chat API
2. Chat API → Stream Manager
3. Stream Manager → AI Service
4. AI Service → BuilderAgent
5. BuilderAgent → Claude API (with SYSTEM_MESSAGE + Memory)
6. Claude API → Tool Calls
7. Tools → Execute (Morph/MCP/Built-in)
8. Tool Results → BuilderAgent
9. BuilderAgent → Next Step or Finish
10. Streaming Response → Client (SSE)
11. Messages → PostgreSQL Memory
12. Stream State → Redis


KEY CONFIGURATION VALUES
══════════════════════════════════════════════════════════════════════════

- maxSteps: 100
- maxOutputTokens: 64000
- lastMessages in Memory: 1000
- Redis Stream State TTL: 15 seconds
- Keep-Alive Interval: 5 seconds
- Wait for Stream Stop: 60 seconds (max)
```

---

## Резюме

### Основные Пайплайны

1. **Create App Pipeline**
   - Создание нового приложения от нуля
   - Git repo → Dev server → Database → Memory → AI stream

2. **Chat Pipeline**
   - Обработка пользовательских сообщений
   - Concurrency control → Dev server → Streaming

3. **AI Agent Execution Pipeline**
   - Внутренняя работа агента
   - Memory → Prompt → Claude → Tools → Loop

4. **Tool Execution Pipeline**
   - Выполнение различных инструментов
   - Built-in → Morph → MCP

### Ключевые Промты

1. **SYSTEM_MESSAGE:** Базовые инструкции для агента
2. **Tool Descriptions:** Как использовать каждый инструмент
3. **Memory Context:** История разговора
4. **User Messages:** Текущие запросы

### Поток Данных

```
User → API → Stream Manager → AI Service → Agent → Claude API
                                                        ↓
                                                      Tools
                                                        ↓
Memory ← Messages ← Results ← Tool Execution
```

### Инфраструктура

- **PostgreSQL:** Постоянное хранилище (apps, messages, threads)
- **Redis:** Временное состояние (streams, pub/sub)
- **Freestyle:** Dev server, git, MCP
- **Anthropic:** Claude AI модель

---

*Документация создана: 2025-11-13*
*Все пайплайны описаны и задокументированы*
