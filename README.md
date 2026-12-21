# How to let an AI agent use websites that need a login (2026)

To let an AI agent work on a site behind a login, give it a browser that keeps state between runs, and decide how it signs in: either you log in once and the provider saves the session (a "profile" or "context"), or the agent signs in itself with credentials it never sees in the prompt (a vault or managed identity). Hosted browser providers that support this include Browserbase, Steel, Hyperbrowser, Kernel, Browserless, Anchor Browser, Browser Use Cloud and TinyFish. For forms and multi-step tasks, a web agent API (TinyAgent, Browser Use's Agent API, Anchor's tasks, or Stagehand on Browserbase) takes a goal in plain language instead of a click script.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinyAgent (one of the options below). Every cell paraphrases the provider's own docs (linked), read Dec 21, 2026. Prices, limits and success-rate claims are left out on purpose. Vendors are welcome to open an issue or PR to correct their row.

## Three ways to handle the login

| Approach | How it works | When to use it |
|---|---|---|
| **Saved session** | You (or a script) log in once in a setup browser; the provider saves cookies and storage; later runs start already signed in | Sites where sessions last days or weeks |
| **Stored credentials** | Credentials live in a vault or identity on the provider; the agent signs in again when the session expires, and the password never enters the prompt | Sessions that expire often, or many accounts |
| **Your own browser** | The agent drives a browser where you are already signed in | Personal tasks on one machine; not for production |

Never put a password in the agent's goal or prompt: anything in the prompt can end up in logs, traces or model output.

## Saved sessions and stored credentials, by provider

| Provider | Saved session | Stored credentials |
|---|---|---|
| [Browserbase](https://docs.browserbase.com/platform/browser/core-features/contexts.md) | Contexts (cookies, localStorage, IndexedDB; `persist: true`) | Not covered on the linked page |
| [Steel](https://steel.dev/llms.txt) | Profiles and session context | Stored credentials |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/sessions/profiles) | Profiles (user data directory; `persistChanges: true`) | Not covered on the linked page |
| [Kernel](https://www.kernel.sh/docs/browsers/profiles) | Profiles (cookies, site data, tabs; `save_changes`) | Not covered on the linked page |
| [Browserless](https://docs.browserless.io/baas/session-management/persisting-state) | Sessions with a `ttl` and an isolated `userDataDir` | Not covered on the linked page |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Browser profiles | Managed authentication: identities that re-authenticate automatically |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | Profiles for login reuse | Not covered on the linked page |
| [TinyFish](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md) | TinyProfiles (setup session, save, then `use_profile: true`) | [TinyVault](https://docs.tinyfish.ai/tinyagent/how-to/vault-login.md): credentials from your connected password manager |

## Filling forms: script or goal?

A **script** (Playwright, Puppeteer) is exact and cheap to rerun, but breaks when the page changes. A **goal** ("apply to this job with the details below and return the confirmation number as JSON") lets a web agent read the page and decide the clicks.

| Web agent API | What you send | Login support |
|---|---|---|
| [TinyAgent (TinyFish)](https://docs.tinyfish.ai/tinyagent/how-to/fill-submit-form-with-vault.md) | A goal and a URL; optional output schema for structured JSON | TinyProfiles and TinyVault |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | A natural-language run on the Hosted Agent API | Profiles |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Natural-language web tasks in a session | Profiles and managed authentication |
| [Browserbase + Stagehand](https://browserbase.com/use-case/browser-mcp) | AI steps inside your own script (open-source framework) | Contexts |

## A worked example with TinyFish

1. Create a TinyProfile and open its setup session; connect Playwright to the returned `cdp_url` and log in ([steps](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md)).
2. Save the profile.
3. Run TinyAgent with the goal and `use_profile: true`. If the session expires, connect TinyVault so the agent can sign in again with credentials from your password manager ([guide](https://docs.tinyfish.ai/tinyagent/how-to/vault-login.md)).

## Checklist before you let an agent into an account

- Use a dedicated account or role with the least access the task needs.
- Keep passwords out of prompts; use a vault or saved session.
- Cap steps per run and log every action; review runs that submit, buy or delete.
- Check the site's terms allow automated access for your use.

## Related

- Cloud browsers for agents compared: [KeithZhai/browserbase-alternatives](https://github.com/KeithZhai/browserbase-alternatives)
- Web search APIs for agents: [KeithZhai/agentic-search-apis](https://github.com/KeithZhai/agentic-search-apis)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
