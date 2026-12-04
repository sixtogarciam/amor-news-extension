Privacy Policy for AMOR News Extension - GSI (AMOR News Analyzer)

Last updated: 4 December 2026

AMOR helps users examine moral framing, manipulative language, emotional intensity and exaggeration in news articles. This policy describes the data handled by version 0.0.4.
Data handled and its purpose
- Authentication information: the AI API key entered by the user is stored for authenticating requests to the corresponding provider. No API key is bundled with the extension.
- Website content: while the analyzer is enabled, AMOR extracts a detected article's headline and readable body to produce the analysis, charts and keyword highlights. The optional Analysis Tweak is also used in the analysis.
- Current-page context: AMOR checks the page domain and path and reads article metadata or the page title to determine whether the page is a supported news article. It does not access the Chrome browsing-history database or keep a chronological history of visited pages.
- Usage statistics and preferences: AMOR stores aggregate counts of analyses and detected high-emotion or exaggerated content for the user's Reading Stats panel. It also stores display preferences, the analyzer's ON/OFF state, the saved Analysis Tweak and AI configuration. It does not record a log of mouse movements, scrolling or keystrokes.

AI providers and data transmission

The supported providers available through the key field are OpenAI, Google Gemini, Groq and OpenRouter. The extension inspects recognized key formats locally to determine the corresponding provider; it does not send the key to multiple services to identify it.

For AI analysis, the extension sends the article headline and readable text, together with the saved Analysis Tweak, to the configured provider. The API key is sent to that provider to authenticate the request. These connections use HTTPS. There is no developer-operated intermediary server: the developer does not receive the user's API key, article text or reading statistics.

The chosen service processes the request under its own applicable terms and privacy policies. With OpenRouter, requests may also be processed by the model provider used by that service. Provider-side retention and processing are governed by those services and the user's account settings; removing AMOR does not delete data already received by a provider.

AMOR does not automatically switch provider or model after an API error. If AI access fails or returns invalid data, it uses its original local dictionaries. The dictionary fallback does not interpret Analysis Tweak. A failed request may already have transmitted text before the fallback occurs.

Storage, retention and deletion

API configuration, keys, preferences, the saved Analysis Tweak and aggregate counters are stored in Chrome extension storage (chrome.storage.sync). Chrome may synchronize this information through the user's Google account when Chrome Sync is enabled. Storage is therefore not necessarily limited to a single device. Keys retained from earlier versions may remain in extension storage for compatibility.

Article URLs, article text and per-article analysis results are not saved in extension storage. Article content and results are processed in memory to display the current analysis.

Saved settings and aggregate counters persist between sessions. Users can replace the active key or clear it in Settings, edit or clear Analysis Tweak and apply the change, and remove AMOR from Chrome to remove its extension storage. Clearing a key in AMOR does not revoke it at the provider; users manage and revoke API credentials in the corresponding provider account.
User controls and diagnostics
Turning the analyzer OFF removes its panel and highlights and prevents new page analyses. Requests already sent cannot be recalled; their late results are discarded.

Technical messages in the service-worker console record provider/model information and success or error codes. They do not log API keys or article text. They are not transmitted to the developer. The reading panel has no additional indicator distinguishing AI from the dictionary fallback.
Permissions and limited use
Host permissions for the supported news websites allow detecting articles, reading their content and displaying the panel and highlights. Access to api.openai.com, generativelanguage.googleapis.com, api.groq.com and openrouter.ai allows requests to the four supported AI services. This package does not request optional access to arbitrary websites or localhost endpoints.

The storage permission saves the settings and aggregate counters described above.

Data handled by AMOR is used only to provide its news-analysis features and user-facing settings and statistics. The developer does not sell user data, use or transfer it for advertising or unrelated purposes, or use it for creditworthiness or lending decisions. Transfers to AI services and Chrome synchronization are limited to the purposes described in this policy.

Contact

Sixto García Merinero

sixto.gmerinero@alumnos.upm.es
