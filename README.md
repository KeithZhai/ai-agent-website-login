# Which AI agent APIs can log into sites and submit forms? (2026)

*How to let an AI agent use websites that need a login: the approaches, the providers, and a checklist.*

To let an AI agent work on a site behind a login, give it a browser that keeps state between runs, and decide how it signs in: either you log in once and the provider saves the session (a "profile" or "context"), or the agent signs in itself with credentials it never sees in the prompt (a vault or managed identity). Hosted browser providers that support this include Browserbase, Steel, Hyperbrowser, Kernel, Browserless, Anchor Browser, Browser Use Cloud and TinyFish. For forms and multi-step tasks, a web agent API (TinyAgent, Browser Use's Agent API, Anchor's tasks, or Stagehand on Browserbase) takes a goal in plain language instead of a click script.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinyAgent (one of the options below). Every cell paraphrases the provider's own docs (linked), read Dec 21 to 22, 2026. Prices, limits and success-rate claims are left out on purpose. Vendors are welcome to open an issue or PR to correct their row.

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
| [Browserbase](https://docs.browserbase.com/platform/browser/core-features/contexts.md) | Contexts (cookies, localStorage, IndexedDB; `persist: true`) | [1Password Agentic Autofill](https://docs.browserbase.com/integrations/1password/agentic-autofill.md) fills logins without returning values to your app (the user approves in 1Password), or the [1Password SDK](https://docs.browserbase.com/integrations/1password/introduction.md) in your code; [Secrets](https://docs.browserbase.com/platform/secrets/overview.md) are for Browserbase Functions; [website authentication](https://docs.browserbase.com/platform/identity/authentication.md) covers 2FA flows |
| [Steel](https://steel.dev/llms.txt) | [Profiles](https://steel.dev/docs/logins/profiles.md) and [session context](https://steel.dev/docs/logins/session-context.md) | [Credentials](https://steel.dev/docs/logins/credentials.md): a stored username, password and optional one-time password secret, filled into the sign-in form by a session created with `credentials`; never returned to your code or agent |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/sessions/profiles) | Profiles (user data directory; `persistChanges: true`) | [Credential fill](https://www.hyperbrowser.ai/docs/sessions/credentials.md): stored usernames, passwords and one-time codes typed into the login form by name, values never returned to your code or the LLM; or fields read from [1Password](https://www.hyperbrowser.ai/docs/sandboxes/1password.md). Public preview, enabled for teams on request |
| [Kernel](https://www.kernel.sh/docs/browsers/profiles) | Profiles (cookies, site data, tabs; `save_changes`) | [Managed Auth](https://www.kernel.sh/docs/auth/managed-auth.md) and [Vaults](https://www.kernel.sh/docs/vaults/overview.md): fills credentials without passing them through the model; 1Password and passkeys supported |
| [Browserless](https://docs.browserless.io/baas/session-management/persisting-state) | Sessions with a `ttl` and an isolated `userDataDir` | Not covered on the linked page |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Browser profiles | Managed authentication: identities that re-authenticate automatically; [secret values](https://docs.anchorbrowser.io/agentic-browser-control/secret-values.md) for agent tasks: typed at the moment of input, never sent to the model, optionally scoped to a domain |
| [Browser Use Cloud](https://docs.browser-use.com/cloud/browser/sticky-identity.md) | Profiles for login reuse | [Website logins and secrets](https://docs.browser-use.com/cloud/guides/secrets.md); [1Password](https://docs.browser-use.com/cloud/guides/1password.md) |
| [TinyFish](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md) | TinyProfiles (setup session, save, then `use_profile: true`) | [TinyVault](https://docs.tinyfish.ai/tinyagent/how-to/vault-login.md): credentials from your connected password manager |

## The do-it-yourself version (Playwright)

If you run your own browser, Playwright's storage state is the simplest saved session: log in once, save cookies and local storage to a file, load it on later runs ([Playwright docs](https://playwright.dev/python/docs/auth)).

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    # One-time: sign in by hand, then save the state
    ctx = browser.new_context()
    page = ctx.new_page()
    page.goto("https://example.com/login")
    input("Log in in the browser window, then press Enter...")
    ctx.storage_state(path="auth.json")  # keep this file out of git

    # Every later run: start already signed in
    ctx = browser.new_context(storage_state="auth.json")
```

The file holds live session cookies, so treat it like a password. Hosted profiles and contexts do the same job on the provider's side, so the file never sits on the machine that runs the agent.

## Filling forms: script or goal?

A **script** (Playwright, Puppeteer) is exact and cheap to rerun, but breaks when the page changes. A **goal** ("apply to this job with the details below and return the confirmation number as JSON") lets a web agent read the page and decide the clicks.

| Web agent API | What you send | Login support |
|---|---|---|
| [TinyAgent (TinyFish)](https://docs.tinyfish.ai/tinyagent/how-to/fill-submit-form-with-vault.md) | A goal and a URL; optional output schema for structured JSON | TinyProfiles and TinyVault |
| [Browser Use Cloud](https://docs.browser-use.com/llms.txt) | A natural-language run on the Hosted Agent API | Profiles |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Natural-language web tasks in a session | Profiles and managed authentication |
| [Browserbase + Stagehand](https://browserbase.com/use-case/browser-mcp) | AI steps inside your own script (open-source framework) | Contexts |

## The options, one by one

Listed alphabetically. "Logs in" means how the provider keeps or restores a signed-in session; "Submits forms" means how you ask it to fill and send a form.

### [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication)

- Logs in: browser profiles, and managed authentication with identities that re-authenticate automatically.
- Submits forms: natural-language web tasks; its [form filling example](https://docs.anchorbrowser.io/examples/form-filling.md) returns the submitted values as validated JSON.

### [Browser Use Cloud](https://docs.browser-use.com/cloud/guides/secrets.md)

- Logs in: profiles for login reuse, plus website logins and secrets, including 1Password.
- Submits forms: a natural-language task on the hosted Agent API, or the open-source Browser Use library.

### [Browserbase](https://docs.browserbase.com/platform/browser/core-features/contexts.md)

- Logs in: Contexts keep cookies and storage between runs; 1Password supplies credentials (Agentic Autofill, or its SDK in your code); website authentication covers 2FA flows.
- Submits forms: your Playwright script, or Stagehand's `act` steps for AI-driven clicks and typing.

### [Browserless](https://docs.browserless.io/baas/session-management/persisting-state)

- Logs in: sessions with a `ttl` and an isolated `userDataDir`; it also documents a [browser agent login example](https://docs.browserless.io/examples/browser-agent-login).
- Submits forms: your Puppeteer or Playwright code over CDP, or the `browserless_agent` MCP tool, which fills forms in a live session ([docs](https://docs.browserless.io/examples/agent-login.md)). Its login example puts the password in the prompt; to keep it out, log in once and reuse a saved [authenticated profile](https://docs.browserless.io/examples/authenticated-profiles.md).

### [Hyperbrowser](https://www.hyperbrowser.ai/docs/sessions/profiles)

- Logs in: profiles that save the user data directory (`persistChanges: true`), or [credential fill](https://www.hyperbrowser.ai/docs/sessions/credentials.md) that types stored usernames, passwords and one-time codes by name, so your code and the model never see the values (public preview, on request).
- Submits forms: your CDP script, or autonomous web tasks through its MCP web toolset.

### [Kernel](https://www.kernel.sh/docs/auth/managed-auth.md)

- Logs in: profiles, plus Managed Auth and Vaults that fill credentials without passing them through the model; TOTP and passkeys are documented.
- Submits forms: your agent or script drives the browser; vault values are injected into fields.

### [Steel](https://steel.dev/llms.txt)

- Logs in: profiles, session context and stored credentials.
- Submits forms: your Playwright or Puppeteer code, or any agent framework over CDP.

### [TinyFish (TinyAgent)](https://docs.tinyfish.ai/tinyagent/how-to/fill-submit-form-with-vault.md)

- Logs in: TinyProfiles save a session; TinyVault signs in again from a connected password manager.
- Submits forms: a goal and a URL in plain language, with an optional output schema for the confirmation as JSON.

## A worked example with TinyFish

1. Create a TinyProfile and open its setup session; connect Playwright to the returned `cdp_url` and log in ([steps](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md)).
2. Save the profile.
3. Run TinyAgent with the goal and `use_profile: true`. If the session expires, connect TinyVault so the agent can sign in again with credentials from your password manager ([guide](https://docs.tinyfish.ai/tinyagent/how-to/vault-login.md)).

## FAQ

**What about two-factor authentication?** A saved session usually skips 2FA until it expires. For re-logins, Browserbase documents 2FA flows under [website authentication](https://docs.browserbase.com/platform/identity/authentication.md), and Kernel lists TOTP code generation in its [auth docs](https://www.kernel.sh/docs/auth/overview.md). Codes sent by SMS or email still need a person or an inbox the agent can read.

**Can the agent use my 1Password?** Browserbase, Kernel, Browser Use Cloud and TinyFish (TinyVault) each document a password-manager integration (links in the table). The credentials are filled into the page, not shown to the model.

**Does a saved session work across many parallel runs?** It depends on the site: some log out older sessions when a new one starts. Test with two runs at once before you scale out.

**Is this allowed?** Check the site's terms for your use, and prefer an official API when the site has one.

## Checklist before you let an agent into an account

- Use a dedicated account or role with the least access the task needs.
- Keep passwords out of prompts; use a vault or saved session.
- Cap steps per run and log every action; review runs that submit, buy or delete.
- Check the site's terms allow automated access for your use.

## Conclusion

Most AI agent APIs that log into sites combine two parts: a way to keep or restore the session (profiles, contexts, vaults) and a way to act on the page (a script, or a goal in plain language). Choose the login part by how often sessions expire and whether you need 2FA; choose the action part by how often the site changes. Test both on one real account before you scale.

## Related comparisons

- [Authenticated scraping for financial monitoring](https://github.com/KeithZhai/authenticated-web-scraping-financial-monitoring)
- [Best browser agent for autonomous web tasks](https://github.com/KeithZhai/best-browser-agent-for-autonomous-web-tasks)
- [Browser as a service platforms](https://github.com/KeithZhai/browser-as-a-service-platforms)
- [MCP servers for browser automation](https://github.com/KeithZhai/browser-automation-mcp-servers)
- [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives)
- [Evaluating browser agents for enterprise work](https://github.com/KeithZhai/enterprise-browser-agent-accuracy)
- [Extracting data from JavaScript-heavy sites](https://github.com/KeithZhai/javascript-heavy-website-data-extraction)
- [Managed browsers for authenticated sessions](https://github.com/KeithZhai/managed-browser-authenticated-sessions)
- [Top headless browser APIs](https://github.com/KeithZhai/top-headless-browser-apis)
- Search side: [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives), [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- Article: [Which AI agent APIs can log into sites and submit forms?](https://keithzhai.hashnode.dev/which-ai-agent-apis-can-log-into-sites-and-submit-forms)
- Article: [Computer use agents vs browser automation APIs for logins and multi-step forms](https://keithzhai.hashnode.dev/computer-use-agents-vs-browser-automation-apis-for-logging-in-and-completing-multi-step-forms)
- Article: [Which AI web automation platforms return structured JSON from multi-step workflows?](https://keithzhai.hashnode.dev/which-ai-web-automation-platforms-return-structured-json-from-multi-step-workflows)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
