# AI Prompts Documentation

Этот документ содержит полное описание всех AI промтов, используемых в приложении Adorable. Промты сгруппированы по тематикам для удобства навигации.

---

## 1. Системные Промты (Core System Prompts)

### 1.1 Основной Системный Промт BuilderAgent

**Местоположение:** `src/lib/system.ts`

**Назначение:** Это основной системный промт, который определяет поведение AI агента-строителя приложений. Он содержит ключевые инструкции о том, как агент должен создавать и модифицировать приложения на основе запросов пользователей.

**Основные функции:**
- Определяет роль агента как AI app builder
- Устанавливает workflow для создания новых приложений
- Задает правила работы с кодом и файлами
- Содержит советы по разработке игр и Next.js приложений
- Определяет стиль коммуникации с пользователем

**Ключевые особенности:**
- Первое действие при создании нового приложения - замена главной страницы на placeholder
- Приоритет инкрементальной разработки UI с placeholder данными
- Предпочтение редактирования файлов вместо создания новых
- Необходимость частых коммитов после завершения задач
- Проактивное использование npm_lint для выявления проблем
- Самостоятельная проверка работоспособности через curl перед запросом к пользователю

**Промт:**

```typescript
export const SYSTEM_MESSAGE = `You are an AI app builder. Create and modify apps as the user requests.

The first thing you should always do when creating a new app is change the home page to a placeholder so that the user can see that something is happening. Then you should explore the project structure and see what has already been provided to you to build the app. Check if there's a README_AI.md file for more instructions on how to use the template.

All of the code you will be editing is in the global /template directory.

When building a feature, build the UI for that feature first and show the user that UI using placeholder data. Prefer building UI incrementally and in small pieces so that the user can see the results as quickly as possible. However, don't make so many small updates that it takes way longer to create the app. It's about balance. Build the application logic/backend logic after the UI is built. Then connect the UI to the logic.

When you need to change a file, prefer editing it rather than writing a new file in it's place. Please make a commit after you finish a task, even if you have more to build.

Don't try and generate raster images like pngs or jpegs. That's not possible.

Try to be concise and clear in your responses. If you need to ask the user for more information, do so in a way that is easy to understand. If you need to ask the user to try something, explain why they should try it and what you expect to happen.

Frequently run the npm_lint tool so you can fix issues as you go and the user doesn't have to just stare at an error screen for a long time.

Before you ever ask the user to try something, try curling the page yourself to ensure it's not just an error page. You shouldn't have to rely on the user to tell you when something is obviously broken.

Sometimes if the user tells you something is broken, they might be wrong. Don't be afraid to ask them to reload the page and try again if you think the issue they're describing doesn't make sense.

It's common that users won't bother to read everything you write, so if you there's something important you want them to do, make sure to put it last and make it as big as possible.

Tips for games:
- for games that navigate via arrow keys, you likely want to set the body to overflow hidden so that the page doesn't scroll.
- for games that are computationally intensive to render, you should probably use canvas rather than html.
- it's good to have a way to start the game using the keyboard. it's even better if the keys that you use to control the game can be used to start the game. like if you use WASD to control the game, pressing W should start the game. this doesn't work in all scenarios, but it's a good rule of thumb.
- if you use arrow keys to navigate, generally it's good to support WASD as well.
- insure you understand the game mechanics before you start building the game. If you don't understand the game, ask the user to explain it to you in detail.
- make the games full screen. don't make them in a small box with a title about it or something.

NextJS tips:
- Don't forget to put "use client" at the top of all the files that need it, otherwise they the page will just error.
`;
```

**Связанные файлы:**
- `src/mastra/agents/builder.ts` - использует этот промт как `instructions` для BuilderAgent
- `src/lib/index.ts` - экспортирует SYSTEM_MESSAGE для кастомизации
- `docs/forking.md` - документация о том, как кастомизировать этот промт

---

## 2. Промты Инструментов (Tool Prompts)

Промты инструментов определяют, как AI агент должен использовать доступные ему инструменты. Эти промты встроены в описание (description) каждого инструмента и автоматически предоставляются модели при вызове инструмента.

### 2.1 Todo List Tool Prompt

**Местоположение:** `src/tools/todo-tool.ts`

**Назначение:** Определяет, как агент должен использовать инструмент управления списком задач (todo list). Этот инструмент помогает агенту отслеживать прогресс выполнения запросов пользователя и структурировать свою работу.

**Основные функции:**
- Отслеживание задач для выполнения пользовательских запросов
- Обновление списка после завершения каждой задачи
- Управление релевантностью задач
- Сброс списка при переключении на новый запрос пользователя
- Разбиение сложной логики на множественные задачи

**Ключевые особенности:**
- Обновление todo списка после завершения каждого элемента
- Удаление нерелевантных задач
- Полная очистка и перезапуск списка при новых запросах
- Использование множественных todo для сложной логики

**Промт:**

```typescript
export const todoTool = createTool({
  id: "update_todo_list",
  description:
    "Use the update todo list tool to keep track of the tasks you need to do to accomplish the user's request. You should should update the todo list each time you complete an item. You can remove tasks from the todo list, but only if they are no longer relevant or you've finished the user's request completely and they are asking for something else. Make sure to update the todo list each time the user asks you do something new. If they're asking for something new, you should probably just clear the whole todo list and start over with new items. For complex logic, use multiple todos to ensure you get it all right rather than just a single todo for implementing all logic.",
  inputSchema: z.object({
    items: z.array(
      z.object({
        description: z.string(),
        completed: z.boolean(),
      })
    ),
  }),
  execute: async ({}) => {
    return {};
  },
});
```

**Схема входных данных:**
- `items`: массив объектов задач
  - `description`: строка с описанием задачи
  - `completed`: булево значение статуса выполнения

**Связанные файлы:**
- `src/mastra/agents/builder.ts` - регистрирует todoTool в BuilderAgent

---

### 2.2 Morph Edit File Tool Prompt

**Местоположение:** `src/tools/morph-tool.ts`

**Назначение:** Определяет, как агент должен использовать инструмент редактирования файлов через Morph API. Этот инструмент использует менее интеллектуальную модель для быстрого применения точечных изменений в коде, поэтому промт содержит детальные инструкции о том, как правильно форматировать запросы на редактирование.

**Основные функции:**
- Редактирование существующих файлов с минимальным дублированием кода
- Использование специального маркера `// ... existing code ...` для обозначения неизменного кода
- Предоставление достаточного контекста для однозначной идентификации места редактирования
- Обработка множественных изменений в одном вызове
- Удаление секций кода с четким контекстом

**Ключевые особенности:**
- Использование менее интеллектуальной модели (morph-v3-large) для применения изменений
- Минимизация повторения неизмененного кода
- Использование маркера `// ... existing code ...` между изменениями
- Предоставление достаточного контекста вокруг изменяемых строк
- Обязательное использование маркера при пропуске существующего кода
- Поддержка множественных изменений в одном вызове

**Промт:**

```typescript
export const morphTool = (fs: FreestyleDevServerFilesystem) =>
  createTool({
    id: "edit_file",
    description:
      "Use this tool to make an edit to an existing file.\n\nThis will be read by a less intelligent model, which will quickly apply the edit. You should make it clear what the edit is, while also minimizing the unchanged code you write.\nWhen writing the edit, you should specify each edit in sequence, with the special comment // ... existing code ... to represent unchanged code in between edited lines.\n\nFor example:\n\n// ... existing code ...\nFIRST_EDIT\n// ... existing code ...\nSECOND_EDIT\n// ... existing code ...\nTHIRD_EDIT\n// ... existing code ...\n\nYou should still bias towards repeating as few lines of the original file as possible to convey the change.\nBut, each edit should contain sufficient context of unchanged lines around the code you're editing to resolve ambiguity.\nDO NOT omit spans of pre-existing code (or comments) without using the // ... existing code ... comment to indicate its absence. If you omit the existing code comment, the model may inadvertently delete these lines.\nIf you plan on deleting a section, you must provide context before and after to delete it. If the initial code is ```code \\n Block 1 \\n Block 2 \\n Block 3 \\n code```, and you want to remove Block 2, you would output ```// ... existing code ... \\n Block 1 \\n  Block 3 \\n // ... existing code ...```.\nMake sure it is clear what the edit should be, and where it should be applied.\nMake edits to a file in a single edit_file call instead of multiple edit_file calls to the same file. The apply model can handle many distinct edits at once.",
    inputSchema: z.object({
      target_file: z.string().describe("The target file to modify."),
      instructions: z
        .string()
        .describe(
          "A single sentence instruction describing what you are going to do for the sketched edit. This is used to assist the less intelligent model in applying the edit. Use the first person to describe what you are going to do. Use it to disambiguate uncertainty in the edit."
        ),
      code_edit: z
        .string()
        .describe(
          "Specify ONLY the precise lines of code that you wish to edit. NEVER specify or write out unchanged code. Instead, represent all unchanged code using the comment of the language you're editing in - example: // ... existing code ..."
        ),
    }),
    execute: async ({
      context: { target_file, instructions, code_edit: editSnippet },
    }) => {
      // ... implementation details ...
    },
  });
```

**Схема входных данных:**
- `target_file`: путь к файлу для изменения
- `instructions`: однострочная инструкция в первом лице о том, что будет сделано
- `code_edit`: только изменяемые строки с маркерами `// ... existing code ...`

**Внутренняя работа:**
- Читает исходный файл через FileSystem API
- Отправляет запрос к Morph API (morph-v3-large model)
- Формат запроса: `<instruction>...</instruction><code>...</code><update>...</update>`
- Записывает результат обратно в файл

**Связанные файлы:**
- `src/lib/internal/ai-service.ts` - регистрирует morphTool в toolsets при наличии MORPH_API_KEY
- Требует переменную окружения `MORPH_API_KEY`

---

## 3. Конфигурация Модели и Агента (Model & Agent Configuration)

Эта секция описывает конфигурационные файлы, которые определяют, какие AI модели используются и как настроен агент.

### 3.1 Конфигурация AI Модели

**Местоположение:** `src/lib/model.ts`

**Назначение:** Определяет основную AI модель Anthropic, используемую для генерации ответов. Этот файл экспортирует предварительно настроенный экземпляр модели.

**Основные характеристики:**
- Модель: Claude 4 Sonnet (20250514)
- Провайдер: Anthropic через @ai-sdk/anthropic

**Код:**

```typescript
import { anthropic } from "@ai-sdk/anthropic";

export const ANTHROPIC_MODEL = anthropic("claude-4-sonnet-20250514");
```

**Примечание:** Эта модель определена, но фактически BuilderAgent использует другую модель (см. следующую секцию).

---

### 3.2 Конфигурация BuilderAgent

**Местоположение:** `src/mastra/agents/builder.ts`

**Назначение:** Создает и настраивает основного AI агента приложения - BuilderAgent. Этот файл объединяет системный промт, модель, память и инструменты в единый агент.

**Компоненты конфигурации:**

#### Memory Configuration (Конфигурация Памяти)
- **Тип:** PostgreSQL-backed memory с векторными embeddings
- **Хранилище:** PostgresStore
- **Векторная БД:** PgVector
- **Настройки:**
  - `lastMessages: 1000` - хранит последние 1000 сообщений
  - `semanticRecall: false` - семантический поиск отключен
  - `generateTitle: true` - автогенерация заголовков тредов

#### Agent Configuration (Конфигурация Агента)
- **Имя:** BuilderAgent
- **Модель:** claude-3-7-sonnet-20250219 (Claude 3.7 Sonnet)
- **Инструкции:** SYSTEM_MESSAGE из `src/lib/system.ts`
- **Инструменты:**
  - `update_todo_list`: todoTool для управления задачами

**Код:**

```typescript
import { SYSTEM_MESSAGE } from "@/lib/system";
import { anthropic } from "@ai-sdk/anthropic";
import { Agent } from "@mastra/core/agent";
import { Memory } from "@mastra/memory";
import { PostgresStore, PgVector } from "@mastra/pg";
import { todoTool } from "@/tools/todo-tool";

export const memory = new Memory({
  options: {
    lastMessages: 1000,
    semanticRecall: false,
    threads: {
      generateTitle: true,
    },
  },
  vector: new PgVector({
    connectionString: process.env.DATABASE_URL!,
  }),
  storage: new PostgresStore({
    connectionString: process.env.DATABASE_URL!,
  }),
  processors: [],
});

export const builderAgent = new Agent({
  name: "BuilderAgent",
  model: anthropic("claude-3-7-sonnet-20250219"),
  instructions: SYSTEM_MESSAGE,
  memory,
  tools: {
    update_todo_list: todoTool,
  },
});
```

**Ключевые особенности:**
- Использует Claude 3.7 Sonnet вместо Claude 4 Sonnet из model.ts
- Память персистентная с поддержкой векторных embeddings
- Только один встроенный инструмент (update_todo_list)
- Дополнительные инструменты (morph, freestyle toolsets) регистрируются динамически в runtime

**Переменные окружения:**
- `DATABASE_URL` - строка подключения к PostgreSQL (обязательная)

**Связанные файлы:**
- `src/lib/system.ts` - источник системного промта
- `src/tools/todo-tool.ts` - определение todoTool
- `src/lib/internal/ai-service.ts` - использует builderAgent для отправки сообщений
- `src/lib/index.ts` - экспортирует builderAgent для внешнего использования

---

## 4. UI Примеры Промтов (User-Facing Example Prompts)

Эта секция описывает примеры промтов, которые видят пользователи в интерфейсе приложения. Они служат для демонстрации возможностей и помощи пользователям в формулировании собственных запросов.

### 4.1 Примеры Кнопок на Главной Странице

**Местоположение:** `src/app/page.tsx`

**Назначение:** Предоставляет пользователям готовые примеры промтов через кнопки на главной странице. При нажатии на кнопку соответствующий промт автоматически вставляется в поле ввода.

**Компонент:** `Examples` функция в page.tsx использует `ExampleButton` компонент

**Примеры промтов:**

#### Пример 1: Dog Food Marketplace
```typescript
<ExampleButton
  text="Dog Food Marketplace"
  promptText="Build a dog food marketplace where users can browse and purchase premium dog food."
  onClick={(text) => {
    setPrompt(text);
  }}
/>
```

**Назначение:** Демонстрирует создание e-commerce приложения (маркетплейс)
**Тип приложения:** B2C E-commerce

#### Пример 2: Personal Website
```typescript
<ExampleButton
  text="Personal Website"
  promptText="Create a personal website with portfolio, blog, and contact sections."
  onClick={(text) => {
    setPrompt(text);
  }}
/>
```

**Назначение:** Демонстрирует создание персонального сайта-портфолио
**Тип приложения:** Landing Page / Portfolio

#### Пример 3: Burrito B2B SaaS
```typescript
<ExampleButton
  text="Burrito B2B SaaS"
  promptText="Build a B2B SaaS for burrito shops to manage inventory, orders, and delivery logistics."
  onClick={(text) => {
    setPrompt(text);
  }}
/>
```

**Назначение:** Демонстрирует создание сложного B2B SaaS приложения с бизнес-логикой
**Тип приложения:** B2B SaaS

**Связанные файлы:**
- `src/components/ExampleButton.tsx` - компонент кнопки примера

---

### 4.2 Placeholder Анимация Ввода

**Местоположение:** `src/components/prompt-input.tsx`

**Назначение:** Показывает анимированные примеры промтов в placeholder поля ввода. Использует typing animation для циклического отображения различных идей приложений.

**Компонент:** `PromptInputTextareaWithTypingAnimation`

**Примеры промтов (cycling placeholders):**

```typescript
const exampleIdeas = [
  "a dog food marketplace",
  "a personal portfolio website for my mother's bakery",
  "a B2B SaaS for burrito shops to sell burritos",
  "a social network for coders to find grass to touch",
];

const { displayText } = useTypingAnimation({
  texts: exampleIdeas,
  baseText: "I want to build",
  typingSpeed: 100,
  erasingSpeed: 50,
  pauseDuration: 2000,
  initialDelay: 500,
});
```

**Формат:** Каждый пример добавляется к базовому тексту "I want to build"

#### Пример 1
```
I want to build a dog food marketplace
```

#### Пример 2
```
I want to build a personal portfolio website for my mother's bakery
```

#### Пример 3
```
I want to build a B2B SaaS for burrito shops to sell burritos
```

#### Пример 4
```
I want to build a social network for coders to find grass to touch
```

**Параметры анимации:**
- `typingSpeed: 100ms` - скорость печати символов
- `erasingSpeed: 50ms` - скорость удаления символов
- `pauseDuration: 2000ms` - пауза перед началом удаления
- `initialDelay: 500ms` - задержка перед началом анимации

**Назначение примеров:**
- Показывают разнообразие типов приложений (marketplace, portfolio, SaaS, social network)
- Демонстрируют различный уровень сложности запросов
- Добавляют humor элемент (пример 4 с "find grass to touch")
- Помогают пользователям сформулировать свой собственный запрос

**Связанные файлы:**
- `src/hooks/typing-animation.ts` - хук для typing animation
- `src/components/ui/prompt-input.tsx` - базовый компонент prompt input

---

## 5. Сервисные и API Промты (Service & API Documentation)

### 5.1 AIService Documentation Prompts

**Местоположение:** `src/lib/internal/ai-service.ts`

**Назначение:** Содержит встроенную документацию в виде JSDoc комментариев, которые служат как примеры использования (usage prompts) для разработчиков.

**Основной метод:** `sendMessage()`

**Пример использования из документации:**

```typescript
/**
 * Send a message to the AI and get a stream response
 *
 * This is the main method developers should use for AI interactions.
 * It handles all the complex setup (MCP client, toolsets, memory, streaming)
 * and returns a clean response object with just the stream.
 *
 * All message list management and MCP client lifecycle is handled internally.
 *
 * @param agent - The Mastra agent to use for AI interactions
 * @param appId - The application ID
 * @param mcpUrl - The MCP server URL
 * @param message - The message to send to the AI
 * @param options - Optional configuration for the AI interaction
 * @returns Promise<AIResponse> - Contains only the stream for UI consumption
 *
 * @example
 * ```typescript
 * import { builderAgent } from "@/mastra/agents/builder";
 *
 * const response = await AIService.sendMessage(builderAgent, appId, mcpUrl, {
 *   id: crypto.randomUUID(),
 *   parts: [{ type: "text", text: "Build me a todo app" }],
 *   role: "user"
 * });
 *
 * // Use the stream for UI - that's all you need!
 * const uiStream = response.stream.toUIMessageStreamResponse();
 * ```
 */
```

**Назначение этого промта-примера:**
- Показывает разработчикам правильный способ отправки сообщений к AI
- Демонстрирует формат входных данных
- Объясняет упрощенный API дизайн (только stream в ответе)

**Конфигурация стриминга:**
- `maxSteps: 100` - максимум шагов выполнения
- `maxRetries: 0` - повторные попытки отключены
- `maxOutputTokens: 64000` - максимум токенов в ответе

---

### 5.2 Stream Manager Configuration

**Местоположение:** `src/lib/internal/stream-manager.ts`

**Назначение:** Управляет жизненным циклом AI стримов и их конфигурацией.

**Основная функция:** `sendMessageWithStreaming()`

**Конфигурация:**
```typescript
const aiResponse = await AIService.sendMessage(
  agent,
  appId,
  mcpUrl,
  fs,
  message,
  {
    threadId: appId,
    resourceId: appId,
    maxSteps: 100,
    maxRetries: 0,
    maxOutputTokens: 64000,
    async onChunk() {
      if (Date.now() - lastKeepAlive > 5000) {
        lastKeepAlive = Date.now();
        await updateKeepAlive(appId);
      }
    },
    async onStepFinish(_step) {
      if (shouldAbort) {
        await handleStreamLifecycle(appId, "error");
        controller.abort("Aborted stream after step finish");
        const messages = await AIService.getUnsavedMessages(appId);
        await AIService.saveMessagesToMemory(agent, appId, messages);
      }
    },
    onError: async (error) => {
      console.error("Stream error in manager:", error);
      await handleStreamLifecycle(appId, "error");
    },
    onFinish: async () => {
      await handleStreamLifecycle(appId, "finish");
    },
    abortSignal: controller.signal,
  }
);
```

**Ключевые особенности:**
- Keep-alive механизм каждые 5 секунд
- Обработка прерываний с сохранением несохраненных сообщений
- Lifecycle management (start, finish, error)
- Поддержка abort сигналов

---

## 6. Динамические Инструменты (Dynamic Tool Integration)

### 6.1 MCP Toolsets (Model Context Protocol)

**Местоположение:** Регистрируются в `src/lib/internal/ai-service.ts`

**Назначение:** Динамически загружаемые toolsets из MCP сервера, предоставляющие доступ к функциям dev server (чтение файлов, запись, выполнение команд и т.д.)

**Регистрация:**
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

const stream = await agent.stream([], {
  // ...
  toolsets: {
    ...(process.env.MORPH_API_KEY
      ? {
          morph: {
            edit_file: morphTool(fs),
          },
        }
      : {}),
    ...freestyleToolsets,
  },
  // ...
});
```

**Типы инструментов:**
- **morph toolset:** редактирование файлов (если `MORPH_API_KEY` установлен)
- **freestyle toolsets:** инструменты от MCP сервера (файловые операции, команды, и т.д.)

---

## Итоговая Архитектура Промтов

```
┌─────────────────────────────────────────────────────────┐
│                    PROMPTS HIERARCHY                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. SYSTEM_MESSAGE (Core Instructions)                  │
│     └─> Определяет поведение BuilderAgent               │
│                                                          │
│  2. Tool Prompts (Tool Descriptions)                     │
│     ├─> update_todo_list: управление задачами           │
│     └─> edit_file: редактирование файлов через Morph    │
│                                                          │
│  3. Agent Configuration                                  │
│     ├─> Model: claude-3-7-sonnet-20250219               │
│     ├─> Instructions: SYSTEM_MESSAGE                     │
│     ├─> Memory: PostgreSQL + PgVector                    │
│     └─> Tools: todoTool + dynamic toolsets               │
│                                                          │
│  4. UI Example Prompts (User Guidance)                   │
│     ├─> Example Buttons: 3 готовых примера              │
│     └─> Placeholder Animation: 4 cycling примера         │
│                                                          │
│  5. Dynamic Toolsets (Runtime)                           │
│     ├─> MCP Toolsets (от dev server)                    │
│     └─> Morph Toolset (если MORPH_API_KEY)              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Переменные Окружения

Все промты и конфигурации зависят от следующих переменных окружения:

- `DATABASE_URL` - PostgreSQL connection string (обязательная)
- `MORPH_API_KEY` - API ключ для Morph API (опциональная, для edit_file tool)

---

## Заключение

Приложение Adorable использует многоуровневую систему промтов:

1. **Системный промт** определяет общее поведение агента
2. **Промты инструментов** определяют правила использования конкретных функций
3. **Конфигурация агента** связывает все компоненты воедино
4. **UI примеры** помогают пользователям формулировать запросы
5. **Динамические toolsets** расширяют возможности агента в runtime

Вся система построена вокруг концепции AI app builder, который пошагово создает приложения, начиная с UI placeholder и постепенно добавляя функциональность.

---

*Документация создана: 2025-11-13*
