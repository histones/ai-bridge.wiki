# Offline Models

The **Full** JAR includes two quantized models that run on your CPU in pure Java (no Python, no Ollama, no internet)-

- **Qwen2.5-0.5B** - default offline model. Way smarter than SmolLM2 and actually answers questions decently, uses more RAM
- **SmolLM2-135M** - tiny and fast, worse answers, decent fallback if your PC is struggling or Minecraft only has 2 GB of RAM

## Performance and RAM
Models don't load when you launch Minecraft. They only load the first time you ask something, and auto unload after 5 minutes of being idle (you can change this in settings from 0 to 60 minutes)

Thread count defaults to half your CPU cores (capped between 1 and 3) so generating doesn't tank your FPS. You can raise or lower it in settings

If you run Minecraft with 2 GB of RAM or less, stick to SmolLM2 or use the Cloud-only version instead of Qwen

Benchmarks coming later when I have time to test on a few setups
