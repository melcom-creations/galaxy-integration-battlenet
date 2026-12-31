# Changelog

All notable changes to this plugin will be documented in this file.

---

## Version 2.1.23-64bit

### Fixed in Version 2.1.23-64bit

- **Library import:** Starts a fresh OAuth web session for the Battle.net account website when restoring library access, so games can be imported when an existing session would leave Galaxy showing only cached or locally detected titles and the default catalog.

---

## Version 2.1.22-64bit

### Fixed in Version 2.1.22-64bit

- **Session renewal:** Fixed an issue that could reopen the API setup screen or interrupt library access when Blizzard redirected sign-in to a different region than the one selected for games.

---

## Version 2.1.21-64bit

### Fixed in Version 2.1.21-64bit

- **Authentication error handling:** Distinguishes temporary Battle.net server errors, request limits, and malformed OAuth responses from rejected credentials, avoiding unnecessary setup prompts and misleading redirect-URL errors.

### Changed in Version 2.1.21-64bit

- **OAuth service:** Uses Blizzard's global OAuth endpoints outside China for sign-in, token exchange, token validation, and account identification. Game API requests retain the selected region.

---

## Version 2.1.20-64bit

### Added in Version 2.1.20-64bit

- **World of Warcraft: Forever:** Detects the installed `wowf` client in `_forever_` as a separate game, with its own running state and local playtime. Play opens Forever in Battle.net. The Classic beta continues to use the shared World of Warcraft Classic tile.

### Fixed in Version 2.1.20-64bit

- **WoW process separation:** Excludes the Forever client from Retail WoW process tracking when both share an installation folder.

---

## Version 2.1.19-64bit

### Fixed for Version 2.1.19-64bit

- **Overwatch Imports During Statistics Outages:** An unavailable public profile, network failure or invalid statistics response no longer prevents importing the available last-played timestamp. Successfully retrieved online playtime is retained for the same Battle.net account and BattleTag, and missing data is reported as unknown rather than zero. Local playtime still takes precedence. Repeated online lookups are limited to once every five minutes.
- **Public Statistics Request Isolation:** Overwatch statistics requests use a separate public session without the plugin's Blizzard authorization header or login cookies.

### Changed for Version 2.1.19-64bit

- **Overwatch Statistics Provider:** Replaced the failing `owapi.io` source with OverFast's public statistics API. Online playtime continues to cover PC Quick Play and is converted from seconds to Galaxy's minutes. Statistics depend on public profile availability.

---

## Version 2.1.18-64bit

### Fixed in Version 2.1.18-64bit

- **Session renewal:** Allows Battle.net's regional account login redirect, which was previously blocked during automatic reconnection.
- **Saved login sessions:** Preserves cookie domains and paths, repairs conflicting server-session cookies from older versions during renewal, and saves refreshed cookies after successful renewal.
- **Library requests:** Uses the current Battle.net account address and no longer renews the plugin's OAuth session when only the account website rejects a library request.

### Changed in Version 2.1.18-64bit

- **Account library access:** Uses the existing Battle.net login cookies to establish the account website session automatically when needed for importing games.
- **Saved account library:** Keeps a saved copy of successfully imported account games for use when the account website is unavailable.
- **Connection diagnostics:** Logs now identify where automatic session renewal stops, without recording access tokens, authorization codes or cookie values.

---

## Version 2.1.17-64bit

### Fixed in Version 2.1.17-64bit

- **Automatic reconnection:** When a saved access token is no longer valid, the plugin now attempts session renewal during Galaxy startup. If Battle.net requires a new sign-in, the plugin opens the guided setup instead of reporting an immediate login failure.

---

## Version 2.1.16-64bit

### Changed in Version 2.1.16-64bit

- **Local login callback:** Battle.net login now returns to your own computer instead of an external website. Login responses are checked against the current login attempt.
- **Unified connection setup:** One guide covers client creation, every required field, and updates for existing users before each new sign-in. Saved credentials can be reused or replaced in the same window.
- **Callback error guidance:** Detects Blizzard's "Invalid grant type or callback URL is not valid" page and returns to setup with instructions to check the registered address and allow up to 10 minutes after saving.
- **Session renewal:** Uses the plugin's own OAuth client and validates Blizzard redirects before exchanging the authorization code.

Existing users must add `http://127.0.0.1:43821/oauth/callback` to their Blizzard API client's Redirect URLs before the next login. No new API client is required.

---

## Version 2.1.15-64bit

### Fixed in Version 2.1.15-64bit

- **WoW Classic playtime updates:** Reports accumulated playtime to Galaxy when a session ends instead of every minute. Playtime continues to be saved locally every minute.
- **Overwatch playtime sync:** Locally recorded playtime can now sync even when the external Overwatch stats service is unavailable.
- **WoW playtime separation:** Excludes Classic beta processes from regular World of Warcraft tracking, preventing them from being counted toward both games when they share an installation folder.

---

## Version 2.1.14-64bit

### Overview for Version 2.1.14-64bit

Adds automatic discovery of additional installed games and support for all four WoW Classic editions on Windows.

### Added in Version 2.1.14-64bit

- **Automatic game discovery:** Detects additional installed games using Battle.net's local game information, including new installations while Galaxy is running.
- **One WoW Classic tile:** Classic Era, Mists of Pandaria Classic, Burning Crusade Classic Anniversary Edition, and the World of Warcraft: Forever beta share "World of Warcraft Classic", with a combined running state and playtime. Separate edition tiles are not supported with the current GOG catalog mappings.
- **Classic edition selection:** Click Play in Galaxy, choose your edition in Battle.net's World of Warcraft Classic version menu, then click Play there.

Automatic discovery depends on Battle.net's local information and GOG's catalog matching; support for every new game is not guaranteed.

---

## Version 2.1.13-64bit

### Overview for Version 2.1.13-64bit

Moves personal Blizzard OAuth configuration out of the plugin folder and lets users enter it directly in the guided GOG Galaxy setup window.

### Added in Version 2.1.13-64bit

- **Direct credential setup:** The setup window now accepts the Blizzard Client ID and Client Secret and continues directly to the normal Battle.net login. Editing `consts.py` and restarting Galaxy are no longer required.
- **External OAuth configuration:** The first **Connect** action creates `%LOCALAPPDATA%\melcom-creations\GOG Galaxy Integrations\Battle.net\oauth.json` with a credential-free setup marker. **Save and Continue** atomically replaces it with the completed OAuth configuration instead of embedding personal values in plugin code.
- **Protected local storage:** On Windows, the credential payload is encrypted with DPAPI for the current Windows user before it is written to disk.

### Fixed in Version 2.1.13-64bit

- **Setup submission did not finish inside Galaxy:** The form previously redirected to an external Blizzard page that Galaxy did not recognize as the authentication endpoint. Although the plugin captured each submission, Galaxy never called the completion handler and no configuration file was written. The setup now uses the proven local `/complete` callback pattern with an exact loopback URL, allowing Galaxy to continue immediately to the Battle.net login.

### Changed in Version 2.1.13-64bit

- **Update-safe credentials:** Replacing or updating the plugin folder no longer overwrites personal Blizzard OAuth configuration.
- **Credential-free plugin files:** `consts.py` now contains only non-sensitive platform constants. The Client ID and Client Secret are no longer stored anywhere inside the plugin directory.
- **Setup documentation:** `README.md` and `setup.html` now describe the automatic form-based workflow, external storage location, DPAPI protection, and Disconnect behavior.

---

## Version 2.1.12-64bit

### Overview for Version 2.1.12-64bit

Restores launching Diablo IV from GOG Galaxy after a Battle.net client change stopped accepting the previous game family identifier.

### Fixed in Version 2.1.12-64bit

- **Diablo IV no longer started from GOG Galaxy:** Battle.net now identifies the Diablo IV game family as `Fen`. The plugin previously sent the obsolete `D4` family identifier, which Battle.net accepted without launching the game. The launch command now uses the current family identifier.

### Special Thanks for Version 2.1.12-64bit

Special thanks to GOG community member **[MacStew](https://www.gog.com/u/MacStew)** for reporting that Diablo IV could no longer be launched through GOG Galaxy. His report led to the updated Battle.net game family identifier used by this fix.

---

## Version 2.1.11-64bit

### Fixed in Version 2.1.11-64bit

- **Ownership import could remain active after a new login:** The Blizzard ownership and Classic Games endpoints can return HTTP 401 after a stored access token expires. The plugin retries with a refreshed token when cookie authorization is available; otherwise it uses its local-games fallback, allowing the ownership import to finish.
- **Authentication state is validated before use:** Session, OAuth, cached user, and credential data are now checked at each authentication boundary, preventing incomplete login state from causing attribute or subscript errors.
- **Local Battle.net client state is validated before use:** Launcher paths, active processes, and parsed local data are checked before launching, scanning, or updating games, while filesystem access errors are handled through one platform-neutral path.
- **Platform-specific client detection is more robust:** macOS framework loading, process enumeration, and Windows launcher discovery now handle unavailable dependencies and incomplete process information safely.
- **Unsupported operating systems fail explicitly:** Startup now reports that only Windows and macOS are supported instead of continuing with an incomplete platform configuration.
- **Optional local-game data is now validated before use:** Uninstalling or launching a locally detected game no longer assumes that an uninstaller, executable, or macOS bundle identifier is present.

---

## Version 2.1.10-64bit

### Overview for Version 2.1.10-64bit

Documentation-only release. Corrects the OAuth client registration instructions in the setup guide and README, which suggested a client name that is not actually unique and therefore fails during registration.

### Fixed in Version 2.1.10-64bit

- **Client Name suggestion caused a 500 Internal Server Error:** `setup.html` and `README.md` previously suggested using the exact name `GOG Galaxy Plugin` when registering an OAuth client at the Blizzard Developer Portal. Since client names must be globally unique across all Blizzard developer accounts, and this name has already been taken by other users of this and similar plugins, the registration form failed with a `500 Internal Server Error`. The instructions now recommend appending any distinguishing suffix, for example `GOG Galaxy Plugin - MyClient123`.

### Changed in Version 2.1.10-64bit

- **`setup.html`:** Added a warning box explaining the uniqueness requirement and updated the example Client Name and the follow-up step referencing it.
- **`README.md`:** Updated the Client Name table row and added a note explaining the uniqueness requirement.

---

## Version 2.1.9-64bit

### Overview for Version 2.1.9-64bit

This release fixes the install flow for *Warcraft II: Tides of Darkness* so the GOG Galaxy Install button now hands Battle.net the correct internal game UID. After uninstalling the game in Battle.net, the plugin no longer falls back to the generic launcher open action.

### Fixed in Version 2.1.9-64bit

- **Warcraft II install command used the wrong game ID:** GOG Galaxy addressed the title as `w2be`, but Battle.net's install command expected the internal UID `w2`. The plugin now rewrites only this install request so Battle.net receives the ID it actually understands.

### Changed in Version 2.1.9-64bit

- **`plugin.py` – Battle.net install ID remapping:** Added a narrow helper that translates the Galaxy game ID `w2be` to Battle.net's internal install UID `w2` before calling the launcher.
- **`plugin.py` – No broader behavior changes:** Launch and uninstall behavior for the other Battle.net titles remains unchanged.

---

## Version 2.1.8-64bit

### Overview for Version 2.1.8-64bit

Maintenance release focused on robust startup dependency resolution. The plugin now resolves bundled module paths more predictably, reducing startup failures caused by folder-name casing differences.

### Fixed in Version 2.1.8-64bit

- Fixed startup path detection for bundled dependencies.
- `plugin.py` now detects both `modules` and `Modules`, preventing `ModuleNotFoundError` on case-sensitive systems.
- **Improved sys.path handling:** Replaced complex fallback logic with direct, robust path resolution using `os.path.abspath()`. This ensures bundled modules are correctly loaded even with edge-case path configurations.

### Technical Breakdown for Version 2.1.8-64bit

#### 1. Case-insensitive module folder resolution

Startup now checks common module-folder casing variants so dependency discovery does not fail when packaging uses a different capitalization.

#### 2. Path normalization simplification

Path injection logic was reduced to a direct absolute-path strategy, improving readability and lowering edge-case path handling errors.

---

## Version 2.1.7-64bit

### Overview for Version 2.1.7-64bit

This maintenance and optimization release performs a comprehensive cleanup and modernization of the plugin's dependency directory (`/modules/`). It removes obsolete legacy packages, cleanly updates all third-party libraries to their latest stable 2026 versions using the `GalaxyPluginScout` tool, and installs official metadata (`.dist-info`) records for robust runtime execution.

### Changed in Version 2.1.7-64bit

- **Full Dependency Modernization:** Successfully updated the entire third-party library suite to their latest stable releases using pip-targeted wheel resolution (Python 3.13, 64-bit):
  - `aiohttp` updated to **v3.14.1**
  - `yarl` updated to **v1.24.2**
  - `multidict` updated to **v6.7.1**
  - `propcache` updated to **v0.5.2**
  - `requests` updated to **v2.34.2**
  - `urllib3` updated to **v2.7.0**
  - `idna` updated to **v3.18**
  - `chardet` updated to **v7.4.3**
  - `charset_normalizer` updated to **v3.4.7**
  - `aiosignal` updated to **v1.4.0**
  - `frozenlist` updated to **v1.8.0**
  - `aiohappyeyeballs` updated to **v2.6.2**
  - `certifi` updated to **v2026.6.17**
  - `psutil` updated to **v7.2.2**
- **Standardized API Mappings:** Re-aligned core GOG Galaxy and serialization schemas by mapping the local `galaxy` folder to the official PyPI `galaxy_plugin_api` (**v0.71**) distribution, and the `google` namespace to the modern `protobuf` (**v7.35.1**) library.
- **Metadata Integration:** All updated packages now include their official `.dist-info` metadata directories in `/modules/`, ensuring reliable package tracking and standard-compliant Python imports.

### Fixed in Version 2.1.7-64bit

- **Obsolete Dependency Pruning (Zero-Leak Cleanup):** Cleanly pruned several deprecated, redundant, or unused legacy libraries from `/modules/` to reduce clutter and filesystem footprint:
  - Removed `cffi` (no longer required by modern active dependencies).
  - Removed the redundant `examples/` folder.
  - Removed `six.py` (obsolete Python 2 compatibility layer).
- **Consolidated Attribute Namespace:** Unified the redundant update pipeline for the `attr` and `attrs` directories, ensuring only verified modern `attrs` (**v26.1.0**) packages are processed.

---

## Version 2.1.6-64bit

### Overview for Version 2.1.6-64bit

This release introduces a robust, local playtime tracking system with commercial rounding ("kaufmännisch-round") for all Battle.net games. It also implements an advanced hybrid fallback in GOG Galaxy, allowing GOG to display locally accumulated playtime for standard games while preserving the official Overwatch web API statistics.

### Added in Version 2.1.6-64bit

- **Local Playtime Tracking:** Enabled background monitoring of running game processes. The plugin now records session start and end timestamps directly inside the existing `_notify_about_game_stop` execution path, updating last played dates and total minutes dynamically.
- **Kaufmännisch-Round Playtime:** Playtime session tracking now commercially rounds (`round()`) to the nearest minute, preventing strict truncation loss and ensuring even brief playing sessions are credited.

### Changed in Version 2.1.6-64bit

- **Hybrid Playtime Fallback:** Upgraded the `get_game_time()` routine. GOG Galaxy now automatically reads and displays locally tracked, rounded playing times from the persistent cache, falling back to the official Blizzard web API statistics for *Overwatch* as needed.

---

## Version 2.1.5-64bit

### Overview for Version 2.1.5-64bit

This release reorganizes the plugin's file structure by moving third-party libraries and compiled dependencies into a dedicated subfolder, keeping the root directory clean.

### Changed in Version 2.1.5-64bit

- **Directory reorganization:** Moved all utility libraries and third-party dependencies from the root directory into a new `/Modules/` subdirectory.
- **Path configuration:** Updated the entry points (`__init__.py` and `plugin.py`) to automatically add `/Modules/` to the system path (`sys.path`) during startup, ensuring all dependencies are loaded correctly.
- **Code comments cleanup:** Internal code comments were verified and kept strictly in US-English to maintain consistency.

---

## Version 2.1.4-64bit

### Overview for Version 2.1.4-64bit

This release improves the first-time setup experience by replacing the previous external setup-page browser launch with a native GOG Galaxy setup dialog. New users can now complete the initial Battle.net plugin configuration without being redirected to their default web browser.

### Changed in Version 2.1.4-64bit

- **Native GOG Galaxy setup experience:** The setup workflow now uses the GOG Galaxy `web_session` mechanism to display `setup.html` directly inside the client instead of opening the page through the operating system's default browser.
- **Improved onboarding flow:** Users remain inside the GOG Galaxy interface while reviewing the setup instructions and configuring their Battle.net OAuth credentials.

### Technical Notes for Version 2.1.4-64bit

- The setup page is now delivered through the same internal GOG Galaxy dialog mechanism already used by other supported setup workflows.
- Existing authentication behavior, OAuth processing, credential storage, and account linking logic remain unchanged.

### Known Limitation for Version 2.1.4-64bit

- **Warcraft III: Reign of Chaos and Warcraft III: The Frozen Throne setup guidance:** The bundled `wc3_classic_info.html` page still opens through the system browser. A review of the current plugin architecture showed that the page is triggered from the installation notification workflow, while the native GOG HTML dialog mechanism is only exposed through the authentication flow via `NextStep("web_session", ...)`. A direct migration to the native dialog path could not be implemented using the documented and verifiable APIs available in the current codebase without introducing unsupported behavior.

---

## Version 2.1.3-64bit

### Overview for Version 2.1.3-64bit

This release resolves a long-standing false-positive installation state for the Warcraft III classic titles (*Reign of Chaos* and *The Frozen Throne*). Both games were incorrectly detected as installed due to a shared Windows Registry key with Warcraft III: Reforged, making them appear playable in GOG Galaxy while actually being unlaunchable. The fix disables registry-based detection for these two titles entirely and replaces the broken install flow with a local guided setup page that explains both available play routes.

### Fixed in Version 2.1.3-64bit

- **False "Installed" state for Warcraft® III: Reign of Chaos® and Warcraft® III: The Frozen Throne®:** Both classic titles shared the registry path `Warcraft III` under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` with Warcraft III: Reforged. The plugin's `_add_classic_game()` routine in `local_games.py` resolved this key to the Reforged install path and marked both classics as installed and playable — even though their standalone executables were not present. Clicking Play would silently launch Reforged instead. Fixed by setting `registry_path=None` for `w3ROC` and `w3tft` in `definitions.py`, permanently disabling false-positive registry detection for these entries.

- **Unlaunchable classic WC3 titles silently starting Reforged:** Because `install_path` resolved to the Reforged directory, `launch_game()` in `plugin.py` called `subprocess.Popen()` on `Warcraft III.exe` inside that path — which is the Reforged executable. The user clicked a classic game and Reforged launched instead, with no error or indication of what happened.

### Added in Version 2.1.3-64bit

- **`wc3_classic_info.html` – Local Classic Games Setup Guide:** A self-contained HTML guide (matching the visual style of `setup.html`) that opens from the plugin when the user clicks **Install** for either classic WC3 title in GOG Galaxy. The page covers:
  - The prerequisite of owning and having registered a valid product key
  - **Route A (Standalone):** Downloading the classic executables directly from the Blizzard account page under *Account Settings → Games & Subscriptions → Classic Games*
  - **Route B (Battle.net Launcher):** Selecting *Warcraft III – Legacy TFT 1.29* from the version dropdown inside the Reforged launcher (requires Warcraft III: Reforged to be installed)

### Changed in Version 2.1.3-64bit

- **`definitions.py` – `w3ROC` and `w3tft` registry detection disabled:** Both `ClassicGame` entries now omit `registry_path`, `registry_installation_key`, `exe`, and `bundle_id`. This prevents `_add_classic_game()` from ever matching them against the shared Reforged registry key.
- **`plugin.py` – `install_game()` redirects WC3 classics to local info page:** Rather than opening a generic Blizzard download URL (which pointed to the Battle.net launcher rather than the classic download page), `install_game()` now opens `wc3_classic_info.html` for `w3ROC` and `w3tft`, giving the user actionable guidance specific to these titles.

### Technical Breakdown for Version 2.1.3-64bit

#### 1. Root Cause: Shared Registry Key

**Files:** `definitions.py`, `local_games.py`

**Problem:** Blizzard's modern installer for Warcraft III: Reforged registers itself under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Warcraft III` — the same key that was historically used by the classic standalone installers. The plugin's `_add_classic_game()` function opened this key using `winreg.KEY_WOW64_32KEY` (correctly added in 2.1.0 for 32-bit game detection), found a valid `InstallLocation` value pointing to the Reforged directory, and returned a fully populated `InstalledGame` object for both `w3ROC` and `w3tft`. Both entries were marked `playable=True` and `installed=True`.

**Solution:** Set `registry_path=None` for both entries in `definitions.py`. The `_add_classic_game()` guard `if game.registry_path:` causes the function to return `None` immediately, so neither title is ever added to `installed_classic_games`. GOG Galaxy correctly shows them as not installed.

#### 2. Broken Launch Path

**Files:** `plugin.py`

**Problem:** `launch_game()` checked `isinstance(game.info, ClassicGame)` and, finding a match, called `subprocess.Popen(os.path.join(game.install_path, game.info.exe))`. Since `install_path` was the Reforged directory and `exe` was `Warcraft III.exe`, this silently launched Reforged. No error was raised, no feedback was given to the user.

**Solution:** With the registry fix in place, `get_installed_games()` no longer returns entries for `w3ROC` or `w3tft`, so `launch_game()` falls through to `install_game()` instead — which now opens the info page.

#### 3. Guided Setup Page

**Files:** `wc3_classic_info.html`, `plugin.py`

The two classic WC3 titles occupy a unique position: they are real purchased games with no automatic install path the plugin can use. Rather than silently redirecting to a generic URL or doing nothing, `install_game()` now opens a locally bundled HTML page that gives the user the full picture and the correct next steps for their specific situation.

---

## Version 2.1.2-64bit

### Overview for Version 2.1.2-64bit

This maintenance and stability release focuses on improving runtime robustness inside the Battle.net integration. The update hardens background services, reduces the risk of synchronization inconsistencies, improves thread-safety, removes event-loop blocking behavior, and protects the plugin against temporary backend and filesystem failures.

### Fixed in Version 2.1.2-64bit

- **Blocking background synchronization paths:** Removed plugin-adjacent blocking wait behavior that could stall Galaxy-facing execution paths for several seconds.
- **Race condition in running game tracking:** Shared game-monitoring state is now protected against concurrent access from multiple background update sources.
- **Unsafe concurrent data access:** Critical shared structures were hardened to avoid state corruption during simultaneous watcher and updater activity.
- **Background task termination risk:** Unexpected exceptions no longer permanently stop critical watcher or updater tasks.
- **Watcher reliability issues:** Filesystem monitoring paths now recover more gracefully from transient failures.
- **Potential false library modifications during temporary failures:** Synchronization logic is more conservative when backend data sources are temporarily unavailable.

### Changed in Version 2.1.2-64bit

- **Thread synchronization improved:** Internal watcher and updater coordination now uses safer access patterns for shared runtime state.
- **Background services hardened:** Long-running tasks now tolerate unexpected runtime failures more gracefully.
- **Library synchronization behavior improved:** Existing user data is preserved whenever source validity cannot be established with certainty.
- **Event-loop compatibility improved:** Internal execution paths were reviewed to minimize unnecessary blocking behavior.

### Technical Breakdown for Version 2.1.2-64bit

#### 1. Removal of blocking wait paths

**Files:** `local_client_base.py`, `local_games.py`

Several execution paths previously relied on blocking waits during background operations. These paths were reworked to avoid unnecessary stalls and reduce the likelihood of delayed Galaxy event processing.

#### 2. Thread-safe running game monitoring

**Files:** `plugin.py`

Access to shared running-game tracking structures is now synchronized, preventing race conditions when multiple background systems report game state changes simultaneously.

#### 3. Background task resilience

**Files:** `watcher.py`, `local_client_base.py`

Critical watcher and updater loops now handle unexpected exceptions more defensively, reducing the risk of silently terminated monitoring services.

#### 4. Synchronization safety improvements

**Files:** `plugin.py`

Library synchronization paths now avoid unnecessary destructive updates during temporary backend failures and prioritize preservation of previously known valid data.

---

## Version 2.1.1-64bit

### Overview for Version 2.1.1-64bit

This release adds a guided one-time setup flow for new users who install the plugin without pre-configured OAuth credentials. A setup page now opens automatically in the browser, and the plugin handles missing credentials gracefully without crashing or showing confusing error dialogs.

### Added in Version 2.1.1-64bit

- **Integrated Setup Page (`setup.html`):** When the plugin detects empty `CLIENT_ID` or `CLIENT_SECRET` values in `consts.py`, it returns a GOG Galaxy `web_session` setup step that loads `setup.html` inside the client. The page provides a step-by-step guide for registering a personal Blizzard OAuth client and entering the credentials, including an explicit reminder to restart GOG Galaxy after saving `consts.py`.

- **Graceful Handling of Missing Credentials:** `authenticate()` now detects empty credentials before attempting any network calls. Instead of triggering a `401 Bad client credentials` dialog or spinning indefinitely on "Wird verknüpft...", the plugin waits 3 seconds and raises `InvalidCredentials`, returning the Connect button to its default state so the user can act on the setup instructions.

### Fixed in Version 2.1.1-64bit

- **`ImportError: cannot import name 'Platform'` on startup:** The platform detection block in `consts.py` lacked an `else` branch for Linux and unrecognized platforms. If `sys.platform` was neither `win32` nor `darwin`, `SYSTEM` remained undefined, causing a `NameError` that aborted the module import before `Platform` could be exported. Added `else: SYSTEM = Platform.LINUX` to resolve this.

---

## Version 2.1.0-64bit

### Overview for Version 2.1.0-64bit

This release resolves the complete OAuth authentication chain for the 64-bit GOG Galaxy client using a custom Blizzard developer OAuth client. The original shared community OAuth credentials had been revoked by Blizzard, making login impossible. Additionally, the `protobuf` library was upgraded and regenerated for full Python 3.13 compatibility, game database coverage was expanded with Diablo IV support, and a login performance improvement was added.

### Added in Version 2.1.0-64bit

- **Custom OAuth Client Support:** The plugin now requires users to register their own free OAuth client at [develop.battle.net](https://develop.battle.net). The original shared `CLIENT_ID` and `CLIENT_SECRET` were revoked by Blizzard. A personal OAuth client restores full login functionality permanently.
  - `CLIENT_ID` and `CLIENT_SECRET` are now configured in `consts.py`
  - `state` parameter added to the OAuth authorization URL (required by Blizzard's updated API)

- **Diablo IV (`fenris`) Support:** Added `fenris` as a proper game entry in `definitions.py`. The Battle.net internal `uninstall_tag` for Diablo IV is `fenris`, not `diablo4`. This caused Diablo IV to be silently skipped with "not known blizzard game" in previous versions.

- **Login Window Pre-warming:** Region detection (`guess_region()`) is now executed in the background during plugin startup (`__delayed_handshake()`). This eliminates the 3–4 second delay users previously experienced before the Battle.net login window appeared after clicking "Connect".

### Fixed in Version 2.1.0-64bit

- **protobuf `TypeError` on startup (Critical):** The bundled `product_db_pb2.py` was generated with an outdated `protoc` compiler and was incompatible with `protobuf >= 4.x`. Regenerated using `grpc_tools.protoc` (Protobuf Python Version 6.33.5). Removed the stale `protobuf-3.7.1-py3.7-nspkg.pth` path file that overrode the updated `google` package.

- **OAuth `400` error – missing `state` parameter:** Blizzard's OAuth authorization endpoint now requires a `state` parameter for CSRF protection. Added `secrets.token_hex(16)` state generation in `http_client.py → authenticate_using_login()`.

- **Silent cookie refresh loop causing disconnect:** After a successful login, the plugin incorrectly triggered `refresh_access_token_with_cookies()` immediately. This method attempts to silently re-authenticate using stored cookies via Blizzard's `account-settings` endpoint — a flow that is not supported with a custom OAuth client, causing an infinite 401 loop and plugin disconnect. Removed the `refresh_cookies()` call from `pass_login_credentials()`.

- **`authentication_lost` fired twice causing GOG Galaxy EOF disconnect:** When `games-and-subs` returned 401, `_authenticated_request()` in `backend.py` called `lost_authentication()` before the fallback in `plugin.py` could handle it gracefully. This sent two `authentication_lost` notifications to GOG Galaxy, which responded with EOF. Fixed by removing `lost_authentication()` from `_authenticated_request()` — error handling is now solely the caller's responsibility.

- **Owned games import failure (`games-and-subs` 401):** Blizzard's `/api/games-and-subs` and `/api/classic-games` endpoints are internal and not accessible to external OAuth clients regardless of scope. `get_owned_games()` in `plugin.py` now catches `AuthenticationRequired` from these endpoints and falls back to the locally installed games from the Battle.net database, returning them as `SinglePurchase`.

- **Duplicate Diablo IV entries:** Both `fenris` (installed, `SinglePurchase`) and `diablo4` (F2P fallback) appeared simultaneously in the library. Fixed by consolidating all `diablo4`/`fenris` mappings in `TITLE_ID_MAP` to point exclusively to `fenris`, and removing the redundant `BlizzardGame('diablo4', ...)` entry.

### Changed in Version 2.1.0-64bit

- **`backend.py` – Simplified `_authenticated_request()`:** Removed the automatic `refresh_cookies()` + `lost_authentication()` retry loop. The method now raises authentication errors directly to the caller.
- **`backend.py` – `refresh_cookies()` is now a no-op:** Silent cookie-based token refresh is not supported with a custom OAuth client. The method logs a debug message and returns immediately.
- **`definitions.py` – `fenris` is now the canonical Diablo IV entry:** All `TITLE_ID_MAP` references to `diablo4` now resolve to `fenris`. The legacy `BlizzardGame('diablo4', ...)` entry has been removed.

### Known Limitations for Version 2.1.0-64bit

> ⚠️ **Game library shows unowned Free-to-Play titles**
>
> Blizzard's `/api/games-and-subs` endpoint is restricted to internal first-party OAuth clients and returns HTTP 401 for any externally registered application, regardless of requested scopes. Because of this, the plugin cannot determine which games you have actually purchased versus which are merely free-to-play. As a result, all F2P titles defined in the plugin (StarCraft, StarCraft II, World of Warcraft, Hearthstone, Heroes of the Storm, Diablo Immortal, Warcraft Rumble, Call of Duty: Modern Warfare / II / III, Black Ops 6, etc.) will always appear in your GOG Galaxy library, even if you have never played or owned them.
>
> **Workaround:** Right-click any unwanted game in GOG Galaxy → **Hide**. The game will no longer appear in your library view.

---

## Version 2.0.0-64bit

### Overview for Version 2.0.0-64bit

A comprehensive modernization of the Battle.net integration for the 64-bit GOG Galaxy client. This release permanently resolves the persistent session drop bug, restores classic game detection, bundles native 64-bit dependencies, and significantly expands game database coverage for modern Blizzard and Activision titles.

### Added in Version 2.0.0-64bit

- **Modern Game Database Expansion:** Completely updated the internal game definitions to support modern Blizzard and Activision releases. The plugin now successfully recognizes, tracks, and launches:
  - Diablo IV
  - Diablo Immortal
  - Warcraft I: Remastered & Warcraft II: Remastered
  - Warcraft: Orcs & Humans (Classic) & Warcraft II: Battle.net Edition
  - Warcraft Rumble
  - Call of Duty: Modern Warfare II, Modern Warfare III, Black Ops 6, and Vanguard
  - Crash Bandicoot 4: It's About Time

- **Native 64-bit Architecture:** Bundled pre-compiled native 64-bit Python 3.13 C-extensions (`aiohttp`, `yarl`, `psutil`, `cffi`, `multidict`, `frozenlist`) to prevent `ImportError` (DLL load failed) crashes under the new GOG Galaxy client.

- **Modern Dependencies:** Added new mandatory network dependencies (`propcache` and `aiohappyeyeballs`) required by the modernized `aiohttp` and `yarl` libraries.

### Fixed in Version 2.0.0-64bit

- **Session Drop Bug (Critical):** Engineered a silent OAuth interceptor mechanism to permanently resolve the notorious "random logout after restart" issue. When the short-lived Blizzard `access_token` expires, the plugin now seamlessly navigates the backend redirect chain using stored cookies, intercepts the new authorization code, and automatically exchanges it for a fresh access token in the background. Users remain logged in indefinitely.

- **Classic Games Detection (64-bit Registry Fix):** Added the `winreg.KEY_WOW64_32KEY` flag to Windows Registry queries in `local_games.py`. The 64-bit Python interpreter now correctly reads from the 32-bit `Wow6432Node` hive, ensuring classic 32-bit Blizzard games (like *Diablo II* and *StarCraft*) are successfully detected as "Installed".

- **Thread Lifecycle Crash:** Replaced the deprecated `isAlive()` method with the modern `is_alive()` in `local_games.py`. This prevents fatal `AttributeError` exceptions during background local game scans under Python 3.13.

- **Plugin Initialization Crash:** Removed the deprecated and deleted `distutils.version` module import from `plugin.py`, fixing immediate `ModuleNotFoundError` crashes upon plugin boot.

### Changed in Version 2.0.0-64bit

- **Update Protection:** Removed `update_url` from `manifest.json` to prevent GOG Galaxy from automatically overwriting this functional 64-bit fix with the legacy 32-bit version from the original repository.

- **Asyncio Modernization:** Updated `asyncio.get_event_loop()` calls to `asyncio.get_running_loop()` where applicable to comply with Python 3.13 standards.

### Technical Breakdown for Version 2.0.0-64bit

#### 1. Session Management: The Permanent Login Fix

**Files:** `http_client.py`, `backend.py`

**Problem:** The original plugin suffered from a critical bug where users were randomly logged out after restarting GOG Galaxy. This occurred because Blizzard's `access_token` has a very short lifespan. While the legacy implementation attempted session refresh using stored cookies, it failed to properly extract the newly generated authorization code from the OAuth redirect chain, causing authentication to fail and forcing manual re-login.

**Solution:** Implemented `refresh_access_token_with_cookies()`, a sophisticated OAuth interceptor that:

- Detects when the short-lived `access_token` expires
- Navigates the Blizzard backend authorization chain using stored web cookies
- Silently intercepts the new authorization code from the redirect flow
- Automatically exchanges the code for a fresh access token in the background
- Maintains session persistence across client restarts

**Impact:** Users stay permanently logged in without manual intervention.

#### 2. Game Database: Modern Title Support

**Files:** `definitions.py`

**Problem:** GOG Galaxy relies on hardcoded product IDs (NGDP codes) to recognize and launch Battle.net games. The outdated plugin database completely ignored modern releases, meaning contemporary titles like *Diablo IV*, *Warcraft Remastered*, and recent *Call of Duty* franchises would not appear in GOG Galaxy even when installed.

**Solution:** Rebuilt the game definitions database from scratch with:

- Comprehensive ID mappings for all modern Blizzard and Activision titles
- String-based fallback matching for titles with multiple SKU variants
- Support for both regional and seasonal game releases
- Proper categorization for remastered vs. classic versions

**Impact:** All modern Blizzard and Activision games now integrate seamlessly with GOG Galaxy.

#### 3. 64-bit Architecture & Python 3.13 Compliance

**Files:** `local_games.py`, `plugin.py`

**Problem:** The transition from 32-bit to 64-bit Python 3.13 introduced three critical incompatibilities:

1. The `distutils` module was removed from Python 3.12+, causing immediate boot failures
2. The threading method `isAlive()` was removed in Python 3.10, crashing the local game scanner
3. The 64-bit interpreter queries the 64-bit Windows Registry by default, failing to locate 32-bit classic games stored in the `Wow6432Node` hive

**Solution:** Applied targeted modernization:

- Removed all deprecated `distutils` imports and replaced with standard library equivalents
- Migrated threading calls to use the modern `is_alive()` method
- Added the `winreg.KEY_WOW64_32KEY` flag to all registry queries, enabling the 64-bit interpreter to properly access and detect 32-bit classic game installations

**Impact:** Plugin boots successfully, background game scanning completes without crashes, and classic 32-bit titles are properly detected.

#### 4. Compiled Dependencies: 64-bit Binaries

**Files:** `modules/`

**Problem:** The original plugin shipped with 32-bit compiled C-extensions (`aiohttp`, `yarl`, `psutil`, `cffi`, `multidict`, `frozenlist`) that triggered fatal `ImportError` (DLL load failed) exceptions when loaded under the 64-bit GOG Galaxy client.

**Solution:** Replaced all legacy 32-bit dependencies with:

- Native 64-bit Python 3.13 compiled versions of all C-extensions
- Additional network dependencies (`propcache`, `aiohappyeyeballs`) required by modern `aiohttp` and `yarl` versions
- Proper dependency versioning to ensure compatibility with the Python 3.13 runtime

**Impact:** All network operations execute without DLL load failures, providing stable async communication with Battle.net services.

---

## Version 0.44 and Earlier

*(Legacy releases by [FriendsOfGalaxy](https://github.com/FriendsOfGalaxy) - see the [original repository](https://github.com/FriendsOfGalaxy/galaxy-integration-battlenet/releases) for historical changelog entries.)*
