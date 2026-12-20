# BotDeck

BotDeck connects directly to the Telegram Bot API from this browser. It uses long polling and runs only while the app is open; it is not an always-on server or webhook service.
The header shows the live Telegram connection state. Requests have timeouts, Telegram rate limits are observed, and polling retries after network errors; returning online wakes a pending retry sooner. Keep the app open and the device awake for the bot to receive updates.

## Setup

1. Create a bot with `@BotFather` and paste its token. Spaces and line breaks are ignored; BotDeck checks the token with Telegram's `getMe` method before saving it.
2. No PIN is required. The Telegram token is saved in this browser so the bot reconnects automatically when the app is reopened.
3. To enable AI replies, choose **Google AI Studio** or **OpenRouter** in **Smart**, enter that provider's API key, and select **Test API key**. A key is saved in this browser only after the provider accepts it; a failed check leaves the previous saved key unchanged. Then choose a model and save the other AI settings. Enabling automated AI replies checks the saved key again. Provider keys are saved in this browser with the Telegram token. The app loads available models from the selected provider: OpenRouter models are grouped by live catalog pricing, while Google models are grouped by known free-tier eligibility, paid-only status, or pricing that needs checking.
4. Open **Assistant** to choose Google AI Studio or OpenRouter and select a model for the in-app bot chat. Configure and verify provider keys in **Smart**. The assistant can draft one message or poll for a chat you select, create or update commands and auto-reply rules, schedule a message, broadcast to recipients you select, or change moderation settings. Review and approve each proposed task before it runs. The assistant never chooses Telegram chat IDs; destinations come from the UI.
5. Telegram-side AI replies remain separate: their only available action is optional poll creation in the chat where the request arrived.

AI replies send recent Telegram chat messages and configured instructions to the selected provider over HTTPS. The in-app assistant sends its conversation history and configured instructions to the selected provider. Google free-tier eligibility and quotas depend on account, location, and current Google terms; Google says free-tier data may be used to improve its products. OpenRouter may route requests to an underlying model provider, whose data policy may also apply. OpenRouter prices and free-model availability can change. Review provider data policies and check pricing before enabling AI, especially for paid models.

## Security and availability

Provider keys are entered in a password-masked field and the field is cleared after saving. The Telegram token and provider keys are saved only in this browser's local storage; BotDeck has no backend and does not share them with other BotDeck users. Keys are not included in exported settings. The Telegram token is sent to Telegram, and only the selected AI provider's key and assistant conversation are sent to that provider. Credentials and in-app assistant history are stored **without encryption**. Anyone with access to this browser profile or its developer tools can read them, so use a trusted, private device and do not use a shared browser profile. This browser-only design cannot protect data on a compromised device or browser, and the bot stops polling when the page/browser is closed. Revoke a token with `@BotFather` if it may have been exposed.

Existing credentials encrypted by an older BotDeck version require the previous PIN once to migrate; after migration, they are stored without encryption. If the PIN is unavailable, erase the old vault and reconnect with the bot token and provider keys.

For continuous 24/7 operation, use a separately hosted backend/webhook design; GitHub Pages alone cannot keep a bot running in the background.

## Deploy

1. Keep `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png` together at the published root.
2. Enable GitHub Pages: **Settings -> Pages -> Deploy from branch -> main / root**.
3. Open the published site over HTTPS. The app uses relative asset and service-worker paths, so GitHub project pages (for example, `https://OWNER.github.io/REPOSITORY/`) work without changing a base URL.
4. On supported browsers, use **Install app** or **Add to Home Screen** to open BotDeck in its standalone app layout. The interface adapts to portrait and landscape screens.

GitHub Pages only hosts the browser app; it does not run the bot when the page is closed. No build step or server-side secret storage is provided.
