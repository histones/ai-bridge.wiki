# Commands

## Main commands
- `/ai`, `/bridge`, `/aibridge` - opens settings
- `/ai <message>` - private chat with the AI (only you see it)
- `/ai reset` - clears conversation history
- `/ai cancel` - cancels a running request
- `/ai compact` - summarizes older chat history into a short memory note (cloud models only)
- `/ai model <name>` - switches provider/model without opening settings (has tab complete)

## `/ai model` shortcuts
Local (Full version only)-
- `qwen`, `local`
- `smol`, `smollm`, `smollm2`, `fast`

Cloud-
- `gemini`, `google`, `flash`, `flash-lite`, `lite`, `pro`
- `openai`, `chatgpt`, `gpt`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-4.1-nano`, `gpt-4o-mini`
- `claude`, `anthropic`, `haiku`, `sonnet`, `opus`
- `groq`
- `openrouter`, `or`
- `xai`, `grok`, `grok-3`, `grok-3-mini`
- `ollama`, `custom`

Stuff like `/ai model sonnet` or `/ai model flash` switches both the provider and the model at once

## `@AI` chat trigger
Typing `@AI <message>` (or whatever you changed the trigger to in settings) in chat makes the mod generate a reply and show clickable `[APPROVE]`, `[DENY]`, and `[COPY]` buttons in your chat

- `[APPROVE]` sends the reply to whichever channel you picked (Public Chat, `/pc`, `/gc`, or `/r`)
- `[DENY]` discards it
- `[COPY]` copies it to your clipboard

Nothing gets sent to the server unless you click `[APPROVE]`
