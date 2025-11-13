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

*Pipeline создан: 2025-11-13*
