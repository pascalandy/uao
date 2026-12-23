# D031 Disable by default the built-ins that need resources

Decided 2026-10-23, revised 2026-12-01, 2026-12-02, 2026-12-09, and 2026-12-19. Source: upstream. Status: active.

Eight built-ins ship off by default: `cloud`, `parallel`, `tailscale`, `classify`, `sounds`, `push`, `showme`, and `video` (`d8a65657`, `shared/extension-api.ts`). The user or project enables them through `extensions.enable` (`docs/settings.md`). Update ships on by default (`docs/settings.md`).

**Why.** Most built-ins on this list need their own resource, such as an API key, a backup Worker, or Tailscale (`docs/settings.md`). ShowMe is off by default, and its README says to enable it only in a project that uses previews (`extensions/showme/README.md`). The `video` extension needs a ChatGPT or Codex login, or `OPENAI_API_KEY`; ShowMe requires `video` (`d8a65657`, `extensions/video/README.md`, `docs/settings.md`). The source does not explain the other defaults (`5323967`, `773cdf7a`).

**Rejected.** Every built-in on by default (`3da36b9`).

**Evidence.** `5323967` sets the rule. `fe1c9caa`, `cada8bb7`, and `585db442` added built-ins to the list before v2 removed them. `0c6c0488` removes ACP and Antigravity. `773cdf7a` adds ShowMe to `defaultOff`. `d8a65657` adds `video` to `defaultOff`. `shared/extension-api.ts` holds the current list.
