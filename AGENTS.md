# AGENTS.md — n8n Workflow «Личный бухгалтер»

Этот файл содержит полную спецификацию и пошаговую инструкцию по сборке, настройке и поддержке n8n-воркфлоу **«Личный бухгалтер»** (`личный бухгалтер.json`) — AI-бота в Telegram, который принимает траты текстом, голосовыми сообщениями и PDF-чеками, сохраняет их в Google Таблицы и формирует финансовые отчёты.

---

## 1. Общая архитектура воркфлоу

```mermaid
flowchart LR
    W["Webhook (POST)"] --> SW["Switch"]
    SW -->|"1. Текст"| EF["Edit Fields"]
    SW -->|"2. Аудио"| GF["Get a file (Telegram)"]
    SW -->|"3. ПДФ"| GF1["Get a file1 (Telegram)"]

    EF --> M["Merge 1 (Input 1)"]

    GF --> TR["Transcribe a recording (OpenAI)"]
    TR --> EF1["Edit Fields1"]
    EF1 --> M2["Merge 1 (Input 2)"]

    GF1 --> EX["Extract from File (PDF)"]
    EX --> EF2["Edit Fields2"]

    M --> AG["AI Agent"]
    M2 --> AG
    EF2 --> AG

    LLM["OpenAI Chat Model (gpt-4o)"] -.->|"Chat Model"| AG
    MEM["Simple Memory"] -.->|"Memory"| AG
    GS_GET["Ged_tools (Google Sheets: Read)"] -.->|"Tool"| AG
    GS_ADD["Add_tools (Google Sheets: Append)"] -.->|"Tool"| AG
    CALC["Calculator"] -.->|"Tool"| AG

    AG --> SEND["Send a text message (Telegram)"]
```

**Логика работы:**
1. Telegram отправляет входящее сообщение на `Webhook`.
2. `Switch` определяет тип контента: текст, голосовое сообщение (`voice`) или PDF-документ (`document`).
3. Каждая ветка приводит входящий контент к единому текстовому полю `final_input`:
   - Текст берётся напрямую.
   - Голосовое скачивается из Telegram и расшифровывается через OpenAI Whisper (`Transcribe a recording`).
   - PDF-чек скачивается из Telegram и из него извлекается текст (`Extract from File`).
4. `AI Agent` на базе `gpt-4o` с памятью диалога (`Simple Memory`) анализирует запрос, при необходимости читает или добавляет строки в Google Таблицу и считает суммы через `Calculator`.
5. Ответ агента отправляется обратно пользователю в Telegram (`Send a text message`).

---

## 2. Необходимые подключения (Credentials) и где их взять

Перед запуском в n8n нужно создать **3 подключения** в разделе **Credentials → Add credential**:

| № | Сервис / Тип в n8n | Что нужно вставить | Где это получить |
|---|---|---|---|
| 1 | **Telegram API** (`telegramApi`) | `Access Token` бота | В Telegram откройте [@BotFather](https://t.me/BotFather) → отправьте `/newbot` → задайте имя и username → скопируйте выданный HTTP API token. |
| 2 | **OpenAI** (`openAiApi`) | `API Key` (`sk-...`) | Зайдите на [platform.openai.com/api-keys](https://platform.openai.com/api-keys) → **Create new secret key** → скопируйте ключ. На балансе OpenAI API должны быть средства (Billing). |
| 3 | **Google Sheets OAuth2 API** (`googleSheetsOAuth2Api`) | `Client ID` и `Client Secret` + авторизация Google-аккаунта | 1. Откройте [console.cloud.google.com](https://console.cloud.google.com) и создайте проект.<br>2. В **APIs & Services → Library** включите **Google Sheets API** и **Google Drive API**.<br>3. В **APIs & Services → OAuth consent screen** настройте приложение (External, добавьте свой Gmail в Test users).<br>4. В **APIs & Services → Credentials → Create Credentials → OAuth client ID** (Web application) добавьте в *Authorized redirect URIs* URL из окна настройки Credential в n8n.<br>5. Вставьте `Client ID` и `Client Secret` в n8n и нажмите **Sign in with Google**. |

### Подключение Telegram к Webhook в n8n

После создания узла `Webhook` и активации воркфлоу нужно привязать ваш Telegram-бот к Production URL этого вебхука. Откройте в браузере (или выполните через `curl`):

```text
https://api.telegram.org/bot<ВАШ_TELEGRAM_BOT_TOKEN>/setWebhook?url=<PRODUCTION_URL_ВЕБХУКА_ИЗ_N8N>
```

Если ответ `{"ok":true,"result":true,"description":"Webhook was set"}` — связка готова.

---

## 3. Подготовка Google Таблицы

Создайте новую Google Таблицу со следующими параметрами:
- **Название листа:** `Расходы` (первый лист, `gid=0`).
- **Первая строка (заголовки столбцов A–E, строго с таким же написанием):**

| Столбец | Заголовок | Формат / пример |
|---|---|---|
| **A** | `Дата` | `DD.MM.YYYY` (например, `15.12.2026`) |
| **B** | `Категория` | Одна из 11 категорий (например, `Продукты питания`) |
| **C** | `Сумма` | Только число без валюты (например, `4500`) |
| **D** | `Описание` | Название товара/услуги (например, `Хлеб`, для чеков добавляется `(Чек)`) |
| **E** | `ID месяц и год` | `Месяц ГГГГ г.` (например, `Декабрь 2026 г.`) |

**Где взять `YOUR_GOOGLE_SHEET_ID`:**  
Откройте таблицу в браузере и скопируйте фрагмент URL между `/d/` и `/edit`:
```text
https://docs.google.com/spreadsheets/d/ВОТ_ЭТОТ_ИДЕНТИФИКАТОР/edit#gid=0
```

---

## 4. Полный список нод: где их искать и как настроить

В редакторе n8n нажмите **`+`** (или `Tab`) и введите название из колонки **«Как найти в поиске n8n»**.

### 4.1. Приём и маршрутизация сообщений

| Имя ноды в воркфлоу | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|
| **Webhook** | `Webhook` | `n8n-nodes-base.webhook` (v2.1) | **HTTP Method:** `POST`<br>**Path:** свой уникальный путь (вместо `YOUR_WEBHOOK_PATH`) |
| **Switch** | `Switch` | `n8n-nodes-base.switch` (v3.4) | **Mode:** Rules. Настройте 3 правила (с включённым *Rename Output*):<br>1. `Текст`: `={{ $json.body.message.text }}` → String → `exists`<br>2. `Аудио`: `={{ $json.body.message.voice }}` → Object → `exists`<br>3. `ПДФ`: `={{ $json.body.message.document }}` → Object → `exists` |

### 4.2. Ветка 1 — Текст

| Имя ноды | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|
| **Edit Fields** | `Edit Fields (Set)` | `n8n-nodes-base.set` (v3.4) | Добавьте поле:<br>- Name: `final_input`<br>- Type: `String`<br>- Value: `={{ $json.body.message.text }}` |

### 4.3. Ветка 2 — Голосовые сообщения

| Имя ноды | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|
| **Get a file** | `Telegram` → *File* → *Get a file* | `n8n-nodes-base.telegram` (v1.2) | **Credential:** ваш Telegram API<br>**Resource:** `File`<br>**File ID:** `={{ $json.body.message.voice.file_id }}` |
| **Transcribe a recording** | `OpenAI` → *Audio* → *Transcribe a recording* | `@n8n/n8n-nodes-langchain.openAi` (v2.1) | **Credential:** ваш OpenAI API<br>**Resource:** `Audio`<br>**Operation:** `Transcribe` (автоматически берёт бинарный файл из предыдущей ноды) |
| **Edit Fields1** | `Edit Fields (Set)` | `n8n-nodes-base.set` (v3.4) | Добавьте поле:<br>- Name: `final_input`<br>- Type: `String`<br>- Value: `={{ $json.text }}` |

### 4.4. Ветка 3 — PDF-документы (чеки)

| Имя ноды | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|
| **Get a file1** | `Telegram` → *File* → *Get a file* | `n8n-nodes-base.telegram` (v1.2) | **Credential:** ваш Telegram API<br>**Resource:** `File`<br>**File ID:** `={{ $json.body.message.document.file_id }}` |
| **Extract from File** | `Extract from File` → *Extract from PDF* | `n8n-nodes-base.extractFromFile` (v1.1) | **Operation:** `Extract from PDF` (`pdf`) |
| **Edit Fields2** | `Edit Fields (Set)` | `n8n-nodes-base.set` (v3.4) | Добавьте поле:<br>- Name: `final_input`<br>- Type: `String`<br>- Value: `={{ $json.text }}` |

### 4.5. Объединение и AI-агент

| Имя ноды | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|
| **Merge 1** | `Merge` | `n8n-nodes-base.merge` (v3.2) | Режим по умолчанию (объединяет ветки текста и аудио перед агентом). |
| **AI Agent** | `AI Agent` (раздел *AI*) | `@n8n/n8n-nodes-langchain.agent` (v3.1) | **Source for Prompt:** `Define below`<br>**Prompt (User Message):** `={{ $json.final_input }}`<br>**Options → System Message:** системный промпт с правилами отчётов, категориями, датой `={{ $now.format('DD.MM.YYYY') }}` и инструкциями по вызову инструментов (см. в JSON-файле). |

### 4.6. Подключаемые AI-компоненты (нижние порты `AI Agent`)

Эти ноды добавляются нажатием на **`+`** прямо под узлом `AI Agent` на соответствующих портах (**Chat Model**, **Memory**, **Tool**):

| Порт на `AI Agent` | Имя ноды | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|---|
| **Chat Model** (`ai_languageModel`) | **OpenAI Chat Model** | `OpenAI Chat Model` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` (v1.3) | **Credential:** ваш OpenAI API<br>**Model:** `gpt-4o` |
| **Memory** (`ai_memory`) | **Simple Memory** | `Simple Memory` (Window Buffer Memory) | `@n8n/n8n-nodes-langchain.memoryBufferWindow` (v1.3) | **Session ID:** `Define below` (`customKey`)<br>**Key:** `={{ $('Webhook').item.json.body.message.chat.id }}` |
| **Tool** (`ai_tool`) | **Ged_tools** | `Google Sheets Tool` → *Get Row(s) in Sheet* | `n8n-nodes-base.googleSheetsTool` (v4.7) | **Credential:** ваш Google Sheets OAuth2<br>**Document:** ID вашей таблицы (`YOUR_GOOGLE_SHEET_ID`)<br>**Sheet:** `Расходы` (`gid=0`) |
| **Tool** (`ai_tool`) | **Add_tools** | `Google Sheets Tool` → *Append Row in Sheet* | `n8n-nodes-base.googleSheetsTool` (v4.7) | **Credential:** ваш Google Sheets OAuth2<br>**Operation:** `Append`<br>**Document:** ID вашей таблицы<br>**Sheet:** `Расходы` (`gid=0`)<br>**Columns (Mapping Mode: Map Each Column Manually):** для всех 5 колонок (`Дата`, `Категория`, `Сумма`, `Описание`, `ID месяц и год`) нажмите иконку ✨ **Let the model define this parameter** (`$fromAI(...)`). |
| **Tool** (`ai_tool`) | **Calculator** | `Calculator` | `@n8n/n8n-nodes-langchain.toolCalculator` (v1) | Настроек не требует. |

### 4.7. Отправка ответа пользователю

| Имя ноды | Как найти в поиске n8n | Технический тип (`type`) | Ключевые настройки |
|---|---|---|---|
| **Send a text message** | `Telegram` → *Message* → *Send a text message* | `n8n-nodes-base.telegram` (v1.2) | **Credential:** ваш Telegram API<br>**Chat ID:** `={{ $('Webhook').item.json.body.message.chat.id }}`<br>**Text:** `={{ $json.output }}`<br>**Additional Fields → Append n8n Attribution:** `false` (выкл.) |

---

## 5. Таблица всех связей (Connections)

Соедините ноды строго в таком порядке:

### Основные связи (`main`)
1. `Webhook` → `Switch`
2. `Switch` (выход `Текст`, индекс 0) → `Edit Fields`
3. `Switch` (выход `Аудио`, индекс 1) → `Get a file`
4. `Switch` (выход `ПДФ`, индекс 2) → `Get a file1`
5. `Edit Fields` → `Merge 1` (Input 1 / индекс 0)
6. `Get a file` → `Transcribe a recording` → `Edit Fields1` → `Merge 1` (Input 2 / индекс 1)
7. `Get a file1` → `Extract from File` → `Edit Fields2` → `AI Agent`
8. `Merge 1` → `AI Agent`
9. `AI Agent` → `Send a text message`

### AI-связи (нижние порты `AI Agent`)
- `OpenAI Chat Model` → `AI Agent` (порт `Chat Model` / `ai_languageModel`)
- `Simple Memory` → `AI Agent` (порт `Memory` / `ai_memory`)
- `Ged_tools` → `AI Agent` (порт `Tool` / `ai_tool`)
- `Add_tools` → `AI Agent` (порт `Tool` / `ai_tool`)
- `Calculator` → `AI Agent` (порт `Tool` / `ai_tool`)

---

## 6. Быстрый импорт из JSON (вместо ручной сборки)

Если вы не хотите собирать ноды вручную:
1. В n8n нажмите **Create Workflow → меню `...` (справа сверху) → Import from File**.
2. Выберите очищенный файл `личный бухгалтер.json`.
3. Подставьте свои **Credentials** в 7 нодах:
   - OpenAI: `Transcribe a recording`, `OpenAI Chat Model`
   - Telegram: `Get a file`, `Get a file1`, `Send a text message`
   - Google Sheets: `Ged_tools`, `Add_tools`
4. В нодах `Ged_tools` и `Add_tools` замените `YOUR_GOOGLE_SHEET_ID` на ID вашей Google Таблицы.
5. В ноде `Webhook` задайте свой `Path`, активируйте воркфлоу (переключатель **Active** в правом верхнем углу) и зарегистрируйте URL через `setWebhook` в Telegram (см. раздел 2).

---

## 7. Полезные советы и рекомендации для доработки

- **Имена инструментов в промпте:** в системном промпте `AI Agent` упоминаются инструменты `Get_data` и `Add_data`, а ноды называются `Ged_tools` и `Add_tools`. Для максимальной точности вызовов инструментов рекомендуется переименовать ноды в `Get_data` и `Add_data` (или обновить их названия в System Message).
- **Безопасность:** никогда не коммитьте в публичный репозиторий реальные токены, ID личных Google Таблиц, `credentials`, `webhookId`, `instanceId` и заполненный `pinData`.
- **Если бот не отвечает:** проверьте, что воркфлоу переведён в статус **Active**, в Telegram привязан именно **Production URL** (без `-test`), а на аккаунте OpenAI есть положительный баланс.
