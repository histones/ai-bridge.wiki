# Customization

Run `/ai` to open settings (or open it inside OneConfig if you're on 1.8.9 OneClient)

## Chat style
Pick one of the presets (**Skyblock**, **Minimal**, **Classic**, **Neon**, **Clean**) or tweak everything yourself-
- Chat tag (default `AI`) and brackets on/off
- Prefix symbol and separator (default `✦` and `»`)
- Hex colors for the accent, tag, text, `[APPROVE]`, and `[DENY]`
- Mention trigger (default `AI` for `@AI`, change it to `@Steno` or whatever)
- Output mode for `[APPROVE]` (Public Chat, `/pc`, `/gc`, `/r`)

## Prompts and context
- Prompt presets- **Chatbot**, **Skyblock**, **Minimal**, **Grok**, plus **Chat Safe Mode**
- Custom system prompt box for your own instructions
- **History turns** (0 to 20, default 6) - how many back and forth turns the AI remembers
- **Recent chat lines** (0 to 15, default 0) - optionally sends the last few chat messages as context
- **Auto compact** (cloud only) - summarizes old turns once history fills up instead of just dropping them

## Config file
Everything is saved in `.minecraft/config/stenos_ai_bridge.json` if you want to edit it yourself
