# Bring your own key

IRIS Genesis does not resell AI. You connect your own provider key, and the provider bills its usage to you under its own terms and free tier. IRIS X AI never receives your key.

## Gemini (required for the voice assistant)

1. Open [Google AI Studio](https://aistudio.google.com/apikey) and create an API key.
2. In IRIS Genesis, paste it into **Connect IRIS**, or later in **Settings → API keys**.
3. The key is encrypted with Windows data protection and stored on your PC.

Gemini's free tier has rate limits. If IRIS says the quota is used up, wait or enable billing in Google AI Studio.

## Other providers (optional)

IRIS Code and Phantom Web can also use OpenAI, Anthropic, DeepSeek or a local model. Add those keys in the agent's model settings. Each agent also walks the available Gemini Flash models and can fall back to a downloaded local model.

## Keep keys safe

- Never paste a key into chat, an issue or a support email.
- If a key leaks, revoke it at the provider and add a new one.
- API tools you create keep their tokens encrypted. The tokens are not shown to the AI model.
