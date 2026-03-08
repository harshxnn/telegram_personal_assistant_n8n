# Personal Assistant Using Telegram

A conversational personal assistant delivered through **Telegram**, built on **n8n** and powered by **OpenAI**. It handles natural language requests for Google Calendar management and Google Tasks retrieval — supporting both text and voice input.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Usage](#usage)
- [Standalone Calendar API](#standalone-calendar-api)
- [Customization](#customization)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Text and voice input** — Send requests as text or voice notes; voice messages are automatically transcribed via OpenAI Whisper
- **Google Calendar management** — Create and retrieve calendar events using plain English
- **Google Tasks retrieval** — Fetch and summarize task lists on demand
- **Conversation memory** — Maintains context across the last 7 messages for natural, multi-turn interactions
- **Dual-trigger calendar agent** — The calendar sub-workflow operates both as an n8n sub-workflow and as a standalone REST API endpoint

---

## Architecture

This project is composed of two n8n workflows.

### Workflow 1 — Main Telegram Assistant (`Personal_Assistant_Using_Telegram.json`)

Handles all inbound Telegram messages and routes them to the appropriate tool.

```
Telegram Message (text or voice)
        |
        v
   [Switch Node]
   .----+----.
   |         |
 Text      Voice
   |         |
   |    [Get File] --> [Whisper Transcription]
   |         |
   '----+----'
        |
        v
  [Edit Fields]
  (normalize message + sessionId)
        |
        v
   [AI Agent] -- GPT-4.1-mini
        |    |-- Window Memory (last 7 turns)
        |    |-- Google Tasks Tool
        |    '-- Calendar Sub-Workflow Tool --> Workflow 2
        |
        v
[Send Telegram Reply]
```

### Workflow 2 — Calendar Agent (`My_Google_Calendar_Agent_Flow.json`)

A dedicated calendar agent that accepts requests from two entry points.

```
Trigger A: Called by Main Workflow        Trigger B: Direct HTTP Request
[Execute Workflow Trigger]                POST /api-for-calendar
              |                                     |
              '-----------------.------------------'
                                |
                           [AI Agent] -- GPT-4o
                                |    |-- Window Memory
                                |    |-- Create Calendar Event
                                |    '-- Get Calendar Events
                                |
                           [If: webhook?]
                           .----+----.
                        Yes|         |No
                           v         v
                    [Respond to   (return to
                     Webhook]      caller)
```

---

## Tech Stack

| Component            | Technology              |
|----------------------|-------------------------|
| Automation platform  | n8n                     |
| Main AI model        | OpenAI GPT-4.1-mini     |
| Calendar AI model    | OpenAI GPT-4o           |
| Voice transcription  | OpenAI Whisper          |
| Messaging interface  | Telegram Bot API        |
| Task management      | Google Tasks API        |
| Calendar management  | Google Calendar API     |
| Conversation memory  | n8n Window Buffer Memory|

---

## Project Structure

```
.
├── Personal_Assistant_Using_Telegram.json   # Main workflow
├── My_Google_Calendar_Agent_Flow.json       # Calendar sub-workflow
└── README.md
```

---

## Prerequisites

- An [n8n](https://n8n.io) instance (self-hosted or cloud)
- A Telegram Bot token — obtainable via [@BotFather](https://t.me/BotFather)
- An OpenAI API key
- A Google account with the **Calendar** and **Tasks** APIs enabled
- Google OAuth2 credentials configured in n8n

---

## Setup & Installation

### Step 1 — Import Both Workflows

Navigate to **Workflows → Import from File** in your n8n instance and import both files in this order:

1. `My_Google_Calendar_Agent_Flow.json` — import first to obtain its workflow ID
2. `Personal_Assistant_Using_Telegram.json`

### Step 2 — Configure Credentials

Create the following credentials under **Settings → Credentials**:

| Credential Type       | Used In          | Purpose                              |
|-----------------------|------------------|--------------------------------------|
| Telegram API          | Main workflow    | Receive and send messages            |
| OpenAI API            | Both workflows   | Language model and Whisper transcription |
| Google Tasks OAuth2   | Main workflow    | Fetch task lists                     |
| Google Calendar OAuth2| Calendar workflow| Create and retrieve calendar events  |

### Step 3 — Update the Google Calendar ID

In `My_Google_Calendar_Agent_Flow`, replace the hardcoded calendar email with your own Google account address in both nodes:

- **Create an event in Google Calendar**
- **Get many events in Google Calendar**

### Step 4 — Link the Calendar Sub-Workflow

In the main workflow, open the `Call n8n Workflow Tool` node and set the **Workflow ID** to the ID of the imported calendar workflow.

The workflow ID is visible in the URL when the workflow is open:
```
https://your-n8n-instance/workflow/<WORKFLOW_ID>
```

### Step 5 — Update the Google Tasks List ID

In the main workflow, open the `get_many_google_task_tool` node and update the **Task List** to reference your own Google Tasks list.

### Step 6 — Activate Both Workflows

Set both workflows to **Active**. n8n will automatically register the Telegram webhook.

---

## Usage

Once active, open your Telegram bot and send any request as a text or voice message.

**Example requests:**

```
What tasks do I have pending?
Schedule a team sync tomorrow at 2pm for one hour.
What is on my calendar this week?
Create a dentist appointment on Friday at 10am.
Am I free on Monday afternoon?
```

**Voice message flow:**

1. User sends a voice note to the Telegram bot
2. n8n retrieves the audio file from Telegram
3. OpenAI Whisper transcribes it to text
4. The transcription is processed identically to a typed message

---

## Standalone Calendar API

The calendar workflow exposes an independent HTTP endpoint, allowing it to be called from any external system without going through Telegram.

**Endpoint:**
```
POST https://your-n8n-instance/webhook/api-for-calendar
```

**Request body:**
```json
{
  "message": "Do I have any meetings on Thursday?"
}
```

**Response:** Plain-text summary from the AI agent.

---

## Customization

| What to change | Where |
|---|---|
| AI model | `OpenAI Chat Model` node in either workflow |
| Memory window size | `contextWindowLength` in the `Simple Memory` node |
| Additional tools | Attach new tool nodes to the main `AI Agent` |
| Assistant behavior | Edit the system prompt inside the `AI Agent` node |

---

## Contributing

Contributions are welcome. Please open an issue to discuss proposed changes before submitting a pull request.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.