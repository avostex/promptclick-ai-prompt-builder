# PromptClick

Turn a selected web element into a precise prompt for Codex or another coding assistant. No backend, API key or automatic code edits.

## Install

1. Extract PromptClick.zip.
2. Open `chrome://extensions/`, enable Developer mode, choose Load unpacked.
3. Select the PromptClick folder containing manifest.json.

## Use

Open your website (including localhost), click the extension, then Select element. Click an element, describe your change, build and review the prompt, and copy it into Codex. Esc closes the picker. English, Russian, Spanish, Simplified Chinese and Hindi interface languages are included.

## Privacy and limitations

Selection uses activeTab and scripting; storage holds only the language preference. The tool does not send prompts or page data to a server. The prompt includes the page origin/path (not query or fragment), structural selector, element ID/classes, a minimal HTML sketch and selected computed styles and bounds. It excludes input values and page text. IDs, classes and paths can still contain private data: review and edit before copying. The tool does not locate source files, control Codex, or edit your code. Chrome internal pages and cross-origin iframe contents are not supported. Shadow DOM selectors may be incomplete. Clipboard access may be restricted; manual copying is available. The optional donation link opens DonationAlerts.

[Support the project](https://www.donationalerts.com/r/skwait322)

Development build: real-browser testing is required before public release.
