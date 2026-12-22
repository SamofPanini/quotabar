# Changelog

All notable QuotaBar changes should be summarized here before a release is cut.

## Unreleased

- Updated the bundled pricing snapshot (LiteLLM, 2026-12-22) so `gpt-6.3-astra`, `claude-opus-5-6` and `claude-sonnet-5-6` usage is priced in local cost summaries (GPT-6.3 Astra $8 / $0.40 / $40 per million input / cache-read / output tokens, with the higher rate above 272K input tokens; Opus 5.6 $4 / $0.20 / $20; Sonnet 5.6 $2 / $0.10 / $10). The same snapshot returns `gpt-5.6-sol` to its standard rate ($5 / $0.50 / $30) now that the limited-time price has ended; because QuotaBar prices all history with the bundled snapshot, past GPT-5.6 Sol usage is now shown at the standard rate. Prices for other models already priced are unchanged.
- Switching between Claude accounts now always shows the selected account's numbers. Previously the percentage text on a quota card could keep the previous account's value (the bar was right). The service switcher's Claude percentage and the overview's Claude windows also follow the selected account now; the menu bar icon and alerts are unchanged.
- Updated the bundled pricing snapshot (LiteLLM, 2026-11) so `gpt-6.2-sol` and `gpt-6.2-astra` usage is priced, including the higher rate for requests above 272K input tokens. Cached cost results are now tied to the bundled snapshot, so an update no longer serves results computed with the old prices.
- When a Codex sign-in is rejected (401/403), QuotaBar now waits 15 minutes before asking again for that account, unless the sign-in file changes (re-login resumes immediately). The log line now names the account alias. No tokens, emails or account IDs are logged.
- Updated vite to 7.3.8 and vitest to 4.1.12 (npm audit clean).

- Updated the bundled pricing snapshot (LiteLLM, 2026-11-11) so `claude-fable-5-2` usage is priced in local cost summaries ($8 input, $40 output, $0.20 cache read, $10 / $16 for 5-minute / 1-hour cache writes per million tokens). Prices for every model QuotaBar already priced are unchanged; the snapshot is still bundled and nothing is fetched at runtime.
- The shared Fable weekly quota is now labelled "Fable" (and "Fable 7-day" in the overview) instead of "Fable 5": Anthropic reports one Fable limit that also covers Fable 5.2. The quota itself, its parsing and stored fields are unchanged.
- Updated ccstats to 0.11.1: Claude Haiku 5.5 requests with more than 100K input tokens are now priced at the long-context rate instead of the standard rate. Also picks up patched `rustls-webpki` 0.103.16, `webpki-roots` 1.0.12 and `zstd` 0.14.3 (RUSTSEC-2026-0382, -0381, -0391).
- Updated the bundled pricing snapshot (LiteLLM, 2026-11-04) so `gpt-6.1-terra` usage is priced in local cost summaries.
- Claude quota no longer stops refreshing after an out-of-cycle fetch. Previously a fetch triggered outside the polling loop (for example after re-authenticating while an auth error had set a 60-minute retry) left no next poll scheduled, so the numbers stayed stale until a manual refresh. Every fetch now reschedules the next poll, and after an auth error QuotaBar re-checks the local sign-in's expiry every few minutes, fetching again as soon as it changes.
- Resolved Claude and Codex status-page incidents now stay visible for 24 hours with their resolution time ("Resolved by …" when only the time QuotaBar noticed it is known), in a neutral style, at most two per service. They survive restarts, failed status fetches, and turning status checks off and on.
- QuotaBar now keeps a local Claude quota history (`quota-history.jsonl` in its state folder, owner-only permissions): one line per change in the 5-hour or weekly percentage from a real 200 response, plus a heartbeat every 30 minutes, pruned to 120 days. No tokens, cookies, or account identifiers are written.

- When QuotaBar cannot read the local session files for a source, its cost now reads n/a with the footer note "usage files unreadable" instead of $0. On the combined card, the other sources' known amount is kept and shown as a lower bound (`≥`).
- Updated the bundled usage parser (ccstats) to 0.11.0.

- Cost totals no longer count unpriced usage as $0. When some usage has no price, the total is shown as a lower bound (for example `≥ $86.20`, in yellow); a day with no priced usage at all is a gap in the trend and reads n/a.
- The cost footer now names unpriced models, parse errors, estimated pricing, and whether the numbers are cached or stale. The combined card on the All page is now labeled Claude, Codex, Cursor.

- If QuotaBar cannot create its network client with time limits, it now reports a network error and tries again later instead of using a client without time limits.
- A service status component that arrives without a status is now shown as unknown instead of operational.

- When the Claude login expires while your 5-hour window is open, QuotaBar now renews it automatically with one short Haiku message. It never starts a new window. Turn this off under Settings.
- While the Claude login is expired or signed out, the last readings stay visible in gray with the time they were taken.

- Service status now separates the services you use directly (claude.ai, Claude Code, Codex) from the rest. Incidents on the Claude API, Claude Console, Claude Cowork or OpenAI Responses/Login, and any incident that has moved to Monitoring, show a yellow dot instead of a red one.
- The Claude and Codex panels now show each incident's stage (Investigating, Identified, Monitoring) and when it started and was last updated, with dates.
- Codex incidents from status.openai.com now appear in the Codex panel with their name, stage and link.

- QuotaBar now watches status.claude.com and status.openai.com for the services it depends on, shows incidents in the Claude and Codex panels and on the All page, and sends a notification when an incident starts, changes, or is resolved. Turn it off under Settings → Service status.
- During an incident the Claude or Codex menu bar icon shows a red dot. Usage colors are unchanged.
- QuotaBar no longer downloads model prices at runtime. Each release ships a price snapshot taken from LiteLLM (see THIRD_PARTY_NOTICES.md); it is copied into the ccstats price cache only when that cache is missing, unreadable, or older than the snapshot.
- Codex weekly value estimates now use the local price cache instead of downloading prices.
- Cursor cost is off by default. Turn on "Cursor online cost" in Settings to read Cursor usage online with ccstats credentials.
- Refresh no longer runs claude doctor on an expired Claude Code login; it re-reads the local login and checks whether Claude Code is signed out. QuotaBar no longer runs claude doctor at all.
- Add an interface size setting (100%, 125%, 150%) that enlarges text and controls; the panel keeps its tabs and footer reachable on short screens.
- Require macOS 11 or later (the interface size setting uses the native page zoom that macOS 10.15 lacks).
- Tell apart a signed-out Claude Code from an expired login: point to claude auth login and stop offering Ping renewal. QuotaBar no longer runs claude doctor automatically; it only checks the local login status.
- Update ccstats to 0.9.1 from crates.io (current model prices and parsers) and include its version in the cost cache identity.
- Cursor cost now also uses Cursor credentials saved with the ccstats CLI (`credentials.toml`), not only the `CURSOR_API_KEY` / `CURSOR_SESSION_TOKEN` environment variables.
- Discard cached cost snapshots written by a different app version or cache schema, or stamped in the future.
- Let Claude Ping renew an expired Claude Code login.
- Position the tray popover on the display whose menu-bar icon was clicked, including mixed-scale macOS setups.
- Make macOS app install, stop, and relaunch scripts transactional and restrict stopping to the selected app bundle.
- Compact the footer status and return Ping after its first confirmation read while reporting final window confirmation in the background.
- Prevent repeated Claude quota requests after expired OAuth credentials or 429 responses.
- Show each Claude quota card's valid future reset time alongside its relative reset countdown.
- Remove webview opener permissions and route dashboard links exclusively through Rust.
- Drop a late Ping "send anyway?" confirmation when its tab or account changed while the request was in flight, so a cleared confirmation no longer reappears.
- Keep healthy Codex accounts in the menu bar when another account, account info, reset credits, or the profile registry fails; the menu bar only counts fresh reads, and stale accounts stay visible and labeled in the panel.
- Keep Codex and Claude 5-hour usage above 100% as the real value in labels and menu-bar values; progress bars and icons still fill to 100%, and usage never implies permission.
- Show unavailable or invalid Codex credit balances as n/a while preserving zero and Unlimited.
- Ignore stale tray IPC completions when updating each service's skip-cache.
- Add independent Codex and Claude menu-bar icon window selectors for weekly and 5-hour quota views.
- Add an opt-in Ping footer action for opening the selected Codex or Claude 5-hour window with one minimal CLI turn.
- Add a Settings Launch at Login toggle backed by the OS login item.
- Add All / single-service settings presets, and split monthly budgets from alerts.
- Notify at 100% used and when a Codex bonus reset is unused at 100%.
- Keep last Codex weekly value visible as Last estimate when the official week is exhausted, and make leftover bonus resets a dashboard jump.
- Drive the Cursor tray from the Cursor Models pool instead of the highest dashboard bar.
- Stop caching disconnected Cursor payloads so a transient empty body cannot pin "not connected" for 120s.
- Keep Grok pool value available when valid `turn_completed` records omit the optional usage object.
- Keep last-good Cursor usage across 5xx and 429 responses instead of flashing disconnected.
- Toggle the macOS popover from a tray click instead of hiding-on-blur then immediately showing again.
- Collapse cycling macOS tray icons by status-item length instead of removing and recreating NSStatusItems.
- Return Claude last-good quota with an error and a 15-minute age cap instead of presenting hours-old data as a fresh success.
- Keep tray-enabled providers on a 60s poll while the popover is hidden, and stop writing a wall-clock "Updated" stamp onto unchanged tray data.
- Move Claude keychain reads and tray main-thread waits off Tokio worker threads, and rotate the Claude log at 2MB.
- Persist settings and events outside React state updaters, and only clear a toast when it is still the active message.
- Saturate Codex `limit_window_seconds` when converting to minutes so huge API values cannot overflow.
- Pin Codex weekly quota and local cost summaries to one ccstats revision so pricing and dedup stay aligned.
- Detect transient OS errors by errno and error-chain source instead of `os error 24` substrings.
- Scope Codex last-good account info to the current `auth.json` stamp so a transient read cannot show the previous account.
- Scale local Grok CLI cost by the Build product share instead of the full-pool used percent, and stop treating missing product percents as zero in the official total.
- Stop Grok panel validation from comparing estimate fields that the backend copies from the same official payload.

## 0.4.1 - 2026-09-01

- Build separate macOS DMGs for Apple Silicon and Intel runners.
- Build a Linux x64 AppImage on Ubuntu 22.04.
- Read Cursor's current authenticated usage summary and show separate Cursor Models and Other Models usage.
- Require every release manifest to agree on the application version.
- Add SHA-256 manifests to every desktop artifact and an opt-in, fail-closed
  Developer ID signing and notarization path for macOS release candidates.

## 0.4.0 - 2026-08-31

- Keep enabled provider trays as independent macOS menu-bar extras instead of collapsing them into one Codex slot on macOS 26.
- Added Grok Build quota tracking: SuperGrok weekly/monthly pool, product mix, extra credits, and a per-provider tray.
- Estimate SuperGrok pool USD value from ccstats' durable per-inference ledger and cache-aware, long-context pricing, scaled by the official used percent.
- Preserve the exact official Grok billing-window timestamps and fail closed when inference pricing coverage is partial or malformed.
- Added Codex weekly API-equivalent USD and token estimates from the ccstats SDK,
  while keeping estimate failures isolated from official quota and pace data.
- Show the Codex weekly value estimate against the official 7-day window even
  when the local CLI snapshot reports 0% or lives in the primary slot.
- Preserve over-limit Cursor usage while deriving truthful reset dates, normalize only the tray IPC boundary,
  cache generated tray PNGs, and stop Overview cost work while the popover is hidden.
- Updated the application version to 0.4.0 and refreshed the credential-free browser-preview screenshot.

## 0.3.1 - 2026-08-22

- Added a validated Codex weekly quota pace projection, including projected usage at reset, risk status, and estimated depletion time from the ccstats SDK.
- Kept weekly pace failures isolated from official Codex quota data and rejected stale, cross-window, or divergent local snapshots instead of displaying misleading projections.
- Hardened concurrent Codex refreshes and account-scoped quota caching against stale or partial state.
- Made provider switcher transitions transactional and reduced unnecessary forced tray icon resynchronization.
- Reduced repeated local cost parsing with multi-range summaries and cached snapshots.
- Updated the application version to 0.3.1 and refreshed macOS and Windows release artifacts.

## 0.3.0 - 2026-07-17

- Surfaced settings storage read and write failures instead of silently degrading, including background-write failures.
- Prevented stale provider refreshes from overwriting newer state and made popover visibility failures observable and fail closed.
- Committed notification deduplication only after delivery and kept fatal frontend diagnostics safe and observable.
- Removed sensitive Claude credential fragments from diagnostics, unused Codex stats wiring, and the obsolete priority price override.
- Split legacy and redesigned stylesheets into smaller modules without changing their rendered output.
- Created the annotated v0.3.0 source tag. No GitHub Release artifacts were published for this tag.

## 0.2.0 - 2026-07-06

- Added an artifact-only GitHub Actions workflow for macOS and Windows release bundle inspection.
- Added SECURITY, CONTRIBUTING, and CODE_OF_CONDUCT files for public project readiness.
- Replaced the disabled Tauri CSP with a restricted policy for bundled UI assets and IPC.
- Clarified first-release gates, source-build fallback, and the no-auto-publish release boundary.
- Reduced local cost refresh work by using ccstats multi-range summaries for Today, This Week, and This Month in one pass.
- Added a browser-preview demo proof screenshot and documented its no-credential capture scope.
- Report an explicit desktop-backend-unavailable error when the UI is opened outside Tauri.
- Added CI coverage for frontend tests, frontend build, Rust formatting, Rust check, and Rust tests.
- Added GitHub issue templates and a pull request template.
- Documented release artifact paths and current limitations.
- Existing application version. Historical release notes were not tracked before this changelog.
