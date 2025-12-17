# Telegram Chatbot

A simple, lightweight Telegram bot powered by N8N and OpenAI that allows users to interact with AI through Telegram messaging.

**Repository**: [https://github.com/yennares/n8n-telegram-ai-chatbot](https://github.com/yennares/n8n-telegram-ai-chatbot)

![Workflow Screenshot](TelegramScreenshot.png)

## Overview

This workflow creates a stateless conversational AI bot accessible via Telegram (@yennares_bot). Users can send messages directly to the bot and receive AI-generated responses in real-time.

## Features

- **Simple Integration**: Direct Telegram messaging interface
- **AI-Powered**: Uses OpenAI's GPT-4o-mini model
- **Real-time Responses**: Instant message processing and reply
- **Lightweight**: No database or memory persistence
- **Stateless**: Each conversation is independent

## Workflow Architecture

```
Telegram Trigger → AI Agent → OpenAI Chat Model → Telegram Send
```

### Workflow Components

1. **Telegram Trigger**: Listens for incoming messages from users
2. **AI Agent**: Processes the message and coordinates with the OpenAI model
3. **OpenAI Chat Model**: Generates intelligent responses using GPT-4o-mini
4. **Telegram Send**: Sends the AI response back to the user

## Setup Instructions

### Prerequisites

- N8N instance (self-hosted or cloud)
- Telegram account
- OpenAI API key

### Step 1: Create Telegram Bot

1. Open Telegram and search for **@BotFather**
2. Send `/newbot` command
3. Follow the prompts to choose a name and username for your bot
4. BotFather will provide you with an **API token** - save this for later
5. Your bot will be accessible at `@your_bot_username`

### Step 2: Configure N8N Credentials

#### Telegram Credentials

1. In N8N, go to **Credentials** → **New**
2. Select **Telegram API**
3. Enter the **Access Token** from BotFather
4. Test and save the credentials

#### OpenAI Credentials

1. Go to **Credentials** → **New**
2. Select **OpenAI API**
3. Enter your OpenAI **API Key**
4. Save the credentials

### Step 3: Import Workflow

1. In N8N, click **Workflows** → **Import from File**
2. Select `Telegram Chatbot.json` from this directory
3. The workflow will be imported with all nodes configured

### Step 4: Configure Workflow Nodes

#### Telegram Trigger Node

1. Open the **Telegram Trigger** node
2. Select your Telegram credentials
3. Updates to Listen For: **message**
4. Save the node

#### OpenAI Chat Model Node

1. Open the **OpenAI Chat Model** node
2. Select your OpenAI credentials
3. Model: **gpt-4o-mini** (default)
4. Save the node

#### Telegram Send Node

1. Open the **Telegram Send** node
2. Select your Telegram credentials
3. Chat ID: `{{ $('Telegram Trigger').item.json.message.from.id }}`
4. Text: `{{ $json.output }}`
5. Save the node

### Step 5: Activate Workflow

1. Click **Active** toggle to enable the workflow
2. N8N will set up a webhook with Telegram
3. Your bot is now live!

## Usage

1. Open Telegram app
2. Search for your bot (e.g., `@yennares_bot`)
3. Click **Start** or send any message
4. The bot will respond with AI-generated answers
5. Continue the conversation naturally

## Example Conversation

```
User: Hello! What can you help me with?
Bot: Hi! I'm an AI assistant. I can help you with various tasks like:
- Answering questions
- Providing information
- Having conversations
- Solving problems
- And much more!

What would you like to know or discuss?

User: Tell me a fun fact about space
Bot: Here's a fascinating space fact: One day on Venus is longer than one year on Venus!
Venus takes 243 Earth days to rotate once on its axis (one day), but only 225 Earth
days to orbit the Sun (one year). So a Venusian day is actually longer than its year!
```

## Customization

### Modify AI Behavior

Edit the **AI Agent** node to customize the system message:

```
System message: "You are a helpful assistant. Today is: {{ $now }}"
```

Examples:
- `"You are a customer support agent for [Your Company]. Be professional and helpful."`
- `"You are a funny comedian. Respond with humor and wit."`
- `"You are a technical expert. Provide detailed, accurate technical information."`

### Change AI Model

In the **OpenAI Chat Model** node, you can select different models:
- `gpt-4o-mini` (default - fast and cost-effective)
- `gpt-4o` (more capable, higher cost)
- `gpt-3.5-turbo` (faster, lower cost)

## Limitations

- **No Memory**: The bot doesn't remember previous conversations (stateless)
- **No Context**: Each message is processed independently
- **No User Preferences**: No storage of user data or preferences
- **Rate Limits**: Subject to Telegram and OpenAI API rate limits

## Upgrading to Persistent Memory

To add conversation memory, you can extend this workflow with:
- Vector databases (Pinecone, Supabase, etc.) for session-based history
- Traditional databases (PostgreSQL, MongoDB) for user preferences
- N8N's memory nodes for context retention across conversations

## Troubleshooting

### Bot Not Responding

1. Check that the workflow is **Active** (green toggle)
2. Verify Telegram credentials are correct
3. Check OpenAI API key is valid and has credits
4. Review N8N execution logs for errors

### Webhook Issues

1. In N8N, go to **Settings** → **Webhooks**
2. Ensure webhook URL is accessible from the internet
3. If using self-hosted N8N, ensure proper firewall/proxy configuration
4. Try deactivating and reactivating the workflow

### API Rate Limits

- OpenAI: Monitor your usage at https://platform.openai.com/usage
- Telegram: Bots can send ~30 messages per second
- Add rate limiting or queue management if needed

## Technical Details

### Workflow Nodes

| Node | Type | Purpose |
|------|------|---------|
| Telegram Trigger | Trigger | Listens for incoming messages |
| AI Agent | LangChain Agent | Coordinates message processing |
| OpenAI Chat Model | LangChain LLM | Generates AI responses |
| Telegram Send | Action | Sends response to user |

### Data Flow

```json
{
  "message": {
    "text": "User's message",
    "from": {
      "id": 123456789
    }
  }
}
```

↓ Extracted by AI Agent

```json
{
  "chatInput": "User's message"
}
```

↓ Processed by OpenAI

```json
{
  "output": "AI generated response"
}
```

↓ Sent back via Telegram

## Cost Estimation

- **N8N**: Free (self-hosted) or based on your plan
- **Telegram API**: Free
- **OpenAI GPT-4o-mini**: ~$0.15 per 1M input tokens, ~$0.60 per 1M output tokens

Average conversation cost: **~$0.001 - $0.01 per message**

## Security Considerations

- Keep your Telegram bot token secure
- Don't share your OpenAI API key
- Consider rate limiting for production use
- Monitor API usage to prevent abuse
- Implement user authentication if needed

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests at [https://github.com/yennares/n8n-telegram-ai-chatbot](https://github.com/yennares/n8n-telegram-ai-chatbot).

## Support

For issues or questions:
- Check N8N documentation: https://docs.n8n.io
- Telegram Bot API: https://core.telegram.org/bots/api
- OpenAI Documentation: https://platform.openai.com/docs

---

**Bot Username**: @yennares_bot
**Workflow File**: `Telegram Chatbot.json`
**N8N Version**: Compatible with N8N v1.0+
