# Setup and Cloud APIs

## Offline (Full JAR only)
Put the JAR in your `mods` folder, launch Minecraft, and run `/ai <message>` or `/ai` to open settings. You don't need to configure anything

## Cloud APIs
1. Get an API key from one of the providers below
2. Run `/ai` in game and go to the **Cloud** tab
3. Pick the provider, click **Edit**, and paste your key
4. Click **Use This** and **Done**

You can type any model ID into the model box if you don't want the default

---

### Free tier options

#### Gemini (Free tier / Paid)
Default is `gemini-2.5-flash` (pretty fast and good at most stuff). You can also switch to `pro` if you want smarter answers or `flash-lite` for something lighter

Keys- https://aistudio.google | Docs- https://ai.google.dev/gemini-api/docs/api-key

> Sign in to Google AI Studio, hit **Get API key** -> **Create API key**, and copy it. Free tier doesn't need a card, though you will hit the rate limit pretty fast

#### Groq (Free tier / Paid)
Default is `llama-3.3-70b-versatile`. Runs open source models on Groq's hardware so replies come back super fast

Keys- https://console.groq.com/keys | Docs- https://console.groq.com/docs/quickstart

> Open **API Keys** in GroqCloud and create a key. Free tier works with rate limits

#### OpenRouter (Free models + Paid)
Default is `openrouter/free`, which picks a free model for you. One OpenRouter key also lets you use paid models from OpenAI, Anthropic, Google, Meta, etc. without making separate accounts

Keys- https://openrouter.ai/settings/keys | Docs- https://openrouter.ai/docs/quickstart

> Go to **Settings -> Keys** on OpenRouter and click **Create Key**. Leave the model as `openrouter/free` or paste any model ID from their site

---

### Paid APIs

#### ChatGPT / OpenAI (Paid)
Default is `gpt-4.1-mini` (cheap per message and works well). `gpt-4.1` is better for harder questions, `gpt-4.1-nano` is even cheaper

Keys- https://platform.openai.com/api-keys | Docs- https://platform.openai.com/docs/quickstart

> Go to **API keys** -> **Create new secret key** and copy it right away (you can't view it again later). API credits are separate from ChatGPT Plus

#### Claude / Anthropic (Paid)
Default is `claude-haiku-4-5` (fast and cheap). Switch to `sonnet` (`claude-sonnet-4-5`) if you want smarter/more natural replies, or `opus` for the biggest one

Keys- https://console.anthropic.com/settings/keys | Docs- https://docs.anthropic.com/en/docs/get-started/overview

> In the Anthropic Console, go to **Settings -> API Keys** to make a key and add credits under **Billing** (separate from Claude Pro)

#### xAI / Grok (Paid)
Default is `grok-3-mini` (fast reasoning model, leans more casual/snarky especially with the Grok preset). `grok-3` is the bigger version

Keys- https://console.x.ai | Docs- https://docs.x.ai

> Make an API key in the xAI Console and make sure your account has credits enabled

---

### Self hosted / local servers (Free)

#### Ollama
Default is `llama3.2`. Worth using if you have a decent GPU and want bigger local models than the small CPU ones bundled in the Full JAR

Download- https://ollama.com | Docs- https://ollama.com/blog/openai-compatibility

> Install Ollama, run `ollama pull llama3.2`, and keep Ollama running in the background. No API key needed; default URL in the mod is `http://localhost:11434/v1/chat/completions`

#### Custom OpenAI URL / LM Studio
Defaults to `http://localhost:1234/v1/chat/completions` and `gpt-4o-mini` (change the model name to whatever you actually loaded). Works with LM Studio, vLLM, llama.cpp, or any other OpenAI compatible API (free if local, or whatever the host charges)

LM Studio server docs- https://lmstudio.ai/docs/developer/core/server

> In LM Studio, load a model, open the **Developer** tab, and start the local server

---

## Where keys are stored
Keys get saved in `.minecraft/config/stenos_ai_bridge.json` (hidden in the GUI unless you click **Edit**). Don't upload your whole `config` folder anywhere or you'll leak your keys
