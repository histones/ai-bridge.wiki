# Troubleshooting

## Mod won't load / crashes on launch
- **26.4.1-** Make sure you have **Fabric API** installed and you're running **Java 25**
- **1.8.9-** Needs **Java 21+** (OneClient already ships Java 25 so it works there)

## Cloud errors
- **401 / 403-** Bad API key, or your key doesn't have access to the model name you typed
- **429-** Hit your provider's rate limit (happens a lot on Gemini's free tier, wait a bit or switch models)
- **Ollama not connecting-** Make sure Ollama is actually running, the URL is `http://localhost:11434/v1/chat/completions`, and you pulled the model (`ollama pull llama3.2`)

## Offline model lag or out of memory
- Switch to SmolLM2 (`/ai model smol`) or give Minecraft more RAM (3 to 4 GB is plenty for Qwen)
- Lower local threads in settings if your FPS dips while it's generating

## Bugs
Open an issue here- https://github.com/histones/ai-bridge/issues
