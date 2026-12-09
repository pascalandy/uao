# D031 Disable by default the built-ins that need resources

Decided 2026-10-23, revised 2026-12-01 and 2026-12-02. Source: upstream. Status: active.

Twelve built-ins ship off by default: `cloud`, `parallel`, `tailscale`, `health`, `classify`, `phase`, `sounds`, `acp`, `antigravity`, `push`, `viewers`, and `showme` (`shared/extension-api.ts`). The user or project enables them through `extensions.enable` (`docs/settings.md`). Update ships on by default (`7f011b47`). The `video` extension ships on and needs `GEMINI_API_KEY` only for questions (`extensions/video/README.md`).

**Why.** Most built-ins on this list need their own resource, such as an API key, a backup Worker, or Tailscale (`docs/settings.md`). ShowMe is off by default, and its README says to enable it only in a project that uses previews (`extensions/showme/README.md`). The source does not explain these defaults (`5323967`, `773cdf7a`).

**Rejected.** Every built-in on by default (`3da36b9`).

**Evidence.** `5323967` sets the rule. `fe1c9caa`, `cada8bb7`, and `585db442` add `acp`, `antigravity`, and `viewers` to `defaultOff` as the voice and Wire extensions leave it. `773cdf7a` adds `showme` to `defaultOff`. Its README says to enable it only in projects that use previews. The list is in `shared/extension-api.ts`.
