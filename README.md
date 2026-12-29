# Free Claude/Grok/ChatGPT Prompt Creator – AiGodPrompts

**Instantly supercharge your AI prompts.** Works on ChatGPT, Claude, Grok, Gemini, Perplexity, and any webpage with a textarea.

---

## Features

- **8 Enhancement Modes** — Quick Optimize, Coding Master, Marketing Viral, Academic Pro, Creative Genius, SEO Beast, Business Analyst, Iterate/Refine
- **Before/After Diff View** — See exactly what changed, with quality-improvement estimate
- **Personal Library** — Save, tag, search, and one-click reuse custom prompt templates
- **Enhancement History** — Review and re-use any past prompt
- **Floating Toolbar** — Inline enhance button injected near AI chat textareas
- **Global Hotkey** — Ctrl+Shift+E (Cmd+Shift+E on Mac) to enhance from any page
- **Context Awareness** — Pulls last 3–5 messages on supported AI sites for smarter output
- **Bring Your Own API Key** — OpenAI, Anthropic, Gemini, or Grok for AI-powered enhancement
- **Offline / Rule-Based Mode** — Works without any API key using CO-STAR framework templates
- **Privacy-First** — Only the current prompt + short context summary is ever sent; API keys stay local

## Monetization

| Plan | Price | Features |
|------|-------|----------|
| Basic | $0 | 15 enhancements/day, 3 modes, 5 saved templates |
| Premium Monthly | $5.99/mo | Unlimited, all 8 modes, full library + history |
| Premium Annual | $49/yr | Everything in Premium + best value |
| Lifetime | $79 | Everything, forever |

Payments handled by [ExtensionPay](https://extensionpay.com).

**Demo unlock:** Enter any license key starting with `PRO-` in Settings to unlock Premium features for testing.

---

## Install (Load Unpacked)

1. Clone or download this repo
2. Go to `chrome://extensions/`
3. Enable **Developer mode** (top-right toggle)
4. Click **Load unpacked** and select this folder
5. The ⚡ AiGodPrompts icon appears in your toolbar

## Testing on ChatGPT / Claude

1. Navigate to `https://chatgpt.com` or `https://claude.ai`
2. A small **⚡** floating button appears near the chat textarea — click it
3. Type a rough prompt in the popup, select a mode, click **Enhance**
4. View the before/after comparison; click **Paste to Page** to inject the enhanced version
5. OR press **Ctrl+Shift+E** at any time to enhance selected text

## Adding Real Stripe Later

The upgrade buttons currently open `https://promptforge.app/upgrade?plan=...` placeholder URLs.

To go live:
1. Create your products in Stripe Dashboard (monthly/yearly/lifetime)
2. Create payment links or a hosted checkout
3. Replace the `UPGRADE_URLS` object in `popup.js` and `options.js` with your real Stripe URLs
4. Optionally implement webhook → license key delivery, or keep ExtensionPay as the sole payment layer (recommended — ExtPay handles Stripe integration automatically)

ExtensionPay is already fully wired up. Once you publish to the Chrome Web Store and configure the slug `aigodprompts--free-ai-prompt-enhancer` on extensionpay.com, paid users will unlock Premium automatically.

---

## File Structure

```
promptforge/
├── manifest.json       — Extension manifest (MV3)
├── background.js       — Service worker: API calls, ExtPay, daily reset
├── extpay.js           — Self-contained ExtensionPay v3 client
├── content.js          — Floating toolbar, hotkey, auto-paste, context pull
├── content.css         — Injected UI styles
├── popup.html/js/css   — Main popup (Enhance / Library / History / Settings tabs)
├── options.html/js/css — API keys, upgrade page, preferences
└── icons/              — 16/48/128px PNG icons
```
