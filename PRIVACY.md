# Privacy policy: Swarm Rebuild

_Last updated: December 6, 2026_

Swarm Rebuild has two separate modes: the original visual swarm animation and an optional AI redesign feature.

## Original swarm animation

- **Nothing runs until you click, unless you enable autoplay.** By default, the extension uses the browser's active-tab permission. If you enable automatic play, your browser asks for access to every site or the sites you list.
- **Page snapshots stay in the browser.** The classic animation reads page layout and styles locally. If needed, it captures a screenshot of the visible tab to reproduce media. These snapshots are held in the tab's memory and are discarded when the animation ends or the page is left.
- **No analytics or tracking.** The extension does not operate an analytics service, use cookies for tracking, or collect browsing history.
- **Sound is generated locally.** The extension synthesizes music and effects in the browser and never uses your microphone.

## Optional AI redesign

AI redesign is opt-in and only runs after you press **AI redesign page** or **Improve current design** in the extension popup.

- **Your own OpenRouter key.** You provide your own OpenRouter API key. It is stored in the browser's local extension storage on that device and is used to authenticate requests to OpenRouter. Swarm Rebuild does not receive or operate a shared API key.
- **What is sent.** The extension sends your selected model, your redesign instructions, and a limited page summary to https://openrouter.ai/api/v1/chat/completions. The summary can include the page title, origin and path (not query parameters), meta description, visible text, headings, page structure, selected links, and image URLs.
- **What is excluded.** The page analyser does not read form controls or their values, password fields, textareas, selects, or editable fields. However, sensitive information may still appear in ordinary visible page text. Do not run AI redesign on pages containing information you do not want sent to OpenRouter.
- **Third-party processing.** Requests are sent directly from your browser to OpenRouter and then handled by the model provider selected or routed by OpenRouter. OpenRouter's own privacy, retention and provider policies apply. Review OpenRouter's current policies before using the feature.
- **Preview only.** The returned HTML and CSS are sanitized and displayed in an isolated temporary overlay. Closing the preview removes it and reveals the original page. The AI output is a visual prototype; it does not recreate the original site's backend, checkout, account, or application logic.

Swarm Rebuild does not send AI requests in the background. No AI request is made until you explicitly start a redesign.

## Local storage

The extension stores your OpenRouter key, model preference, AI instruction text, and automatic-play preference in the browser's local extension storage. These values are not synced by Swarm Rebuild to a developer-operated server. You can clear the API key by clearing the key field and saving it, or remove the extension.

## Permissions

| Permission | Why |
| --- | --- |
| activeTab | Lets the extension inspect and redesign the current tab after you invoke it, and supports the original swarm animation. |
| scripting | Reads a limited page summary and injects the temporary redesign preview or original animation. |
| storage | Stores your local preferences and your own OpenRouter API key. |
| https://openrouter.ai/* | Sends AI requests directly to OpenRouter when you explicitly start a redesign. |
| Optional access to websites | Used only if you enable automatic playback on selected sites or every site. |

## Contact

Questions: open an issue at <https://github.com/r4ph1-2015/swarm-firefox/issues>.
