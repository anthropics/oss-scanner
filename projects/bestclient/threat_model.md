# BestClient threat model

BestClient is a multiplayer game client based on DDNet and TaterClient. Players browse community servers, play with a primary character and an optional second connection (Dummy), talk, record and replay games, and edit maps alone or with other people. The client runs with the player's OS permissions. A player should be able to join an unfamiliar server without granting its operator access to the rest of the computer.

## Scope and trust

The primary scope is the shipped client, including inherited code and the helpers it launches. BestClient features live mainly in `src/game/client/components/bestclient/`. Their behavior also depends on `src/engine/`, `src/game/client/`, `src/game/editor/`, `src/game/shared/`, the Tater components under `src/game/client/components/tclient/`, and the Rust code linked into the client.

Protect the player's files, unsaved work, installation, credentials, microphone audio, private communications and control over which actions the client performs. Availability matters during play and on the next launch, especially when downloaded content is cached. The highest priorities are content processed without a prompt, isolation between sessions, and actions that persist beyond the current game.

- **Before joining**, server listings, community metadata, icons, previews, invitations and connection links can originate outside the player's control. Browsing a list should grant no server the privileges of an active connection.
- **During play**, the selected server controls game state. Other players influence names, chat, votes, appearance and shared media. Server approval of a message does not establish that its contents are safe for the local machine.
- **During collaboration**, room members may change the shared map. They have no authority over unrelated projects, local settings, credentials or other rooms.
- **On disk**, a downloaded map, recording, image or training file retains its external origin. A user who opens one expects content. A user who explicitly runs a local script or command file is granting different permissions.
- **Across services**, an authenticated connection identifies a service. Its responses may still contain contributions from other users. Each service should receive only the data required for its selected feature.

## Expected behavior by subsystem

### Discovery, networking and game state

The server browser combines HTTP lists, community data, cached results and individual server replies. Names, advertised addresses, counts, flags, player lists and map previews must stay associated with the correct entry as results arrive or expire. Opening a `ddnet://` link authorizes the displayed connection only.

The engine handles connectionless traffic, connected messages, compressed data, snapshots, deltas and translation between protocol versions. Game code consumes the resulting state for prediction, collision, teams, camera movement, spectator mode, the scoreboard and rendering. Invalid or incomplete state should be discarded or end the affected connection cleanly. A remote party should not be able to cause sustained growth in memory, queued work or disk use.

Main and Dummy have separate connection state. Changing the active character, reconnecting, changing maps or following a server redirect must preserve the correct ownership of input, chat and remote console (RCON) privileges. Reuse of a player slot must not transfer a previous occupant's identity or permissions.

### Controls, chat and local commands

Movement helpers, Fast Practice, input timing modes, touch controls, bind wheels and quick binds act on local input. Focus changes, menus, pause, spectating and demo playback should not leave unintended actions active. Distinguish a gameplay timing issue from a remote party gaining control of local actions.

Chat, broadcasts, MOTD, votes, nick styles, clan tags, emoticons and notifications are display data. Rendering them must not trigger actions beyond the player's configured automation. For example, an automatic vote rule has no authority to open links or change binds. Public chat, team chat, whispers and server messages need clear attribution and distinct recipients. Keep local console commands, server commands and chat messages distinct. The admin panel should send RCON credentials only to the server for which the player entered them.

### Maps, editor, training and MultiMapping

Maps reach the client through server downloads, local files, previews, demos, training and collaborative editing. The same content can be read by the datafile loader, collision code, renderer, sound system and editor. Each consumer needs a consistent view of layer dimensions, tile data, groups, quads, envelopes and embedded or referenced resources. Opening a map must not apply its server settings as local client commands.

Training files combine map data with exercise metadata. Loading or leaving a session should preserve unrelated maps, controls and saved progress. The editor's file browser, import, export, autosave, undo and redo must respect the selected project and destination.

In `src/game/editor/multimapping/`, initial map transfer, live edits, shared media, cursors and history can arrive at different stages of a session. An interrupted transfer should leave recoverable local work. An edit for a previous room or map revision must not silently change a different document. Destructive edits within the rights granted to a collaborator are a separate issue from losing unrelated files.

### Recordings, media and presentation

Demo playback reuses parts of the live game pipeline. Opening, seeking, editing or exporting a demo, replay or ghost must keep recorded events separate from live connections and privileged local actions. Rollback recordings should contain only the intended session and time interval. The demo tee editor and video export should preserve the source recording unless the user chooses to replace it.

Skins, animated images, shared gunpacks, catalog assets, community icons, backgrounds, map sounds and previews may be decoded or cached before the player selects them. A valid content hash identifies bytes but says nothing about whether they are safe to decode. Account for total decoded size, frame count, playback duration and repeated loads. The assets editor must keep imported resources separate from existing originals until the user saves changes.

HUD layouts, nameplates, text shaping, UI themes, visual effects and graphics backends must tolerate missing or expired resources. Switching skins, reloading a theme or changing maps should release unused textures, buffers and audio samples. Remote styling should leave the source of a message clear and preserve the visibility of local confirmation dialogs.

### Voice, presence and external integrations

Voice chat uses a Rust QUIC transport and native audio processing with Opus. A voice peer's data should affect only the intended room and speaker. Microphone mute, push-to-talk, automatic activation, local mic check and the optional focus restriction must follow the player's settings. Local monitoring alone should never publish audio. Leaving a room must stop transmission to it and release queued audio for that session.

Client indicators, browser presence, friend and war lists, Discord, Steam and Mumble represent different identities and audiences. A display badge or matching nickname grants no administrative authority. Presence updates and invitations should respect privacy settings, especially after disconnecting or switching servers.

Twitch messages, translation responses, desktop media metadata and lyrics come from separate sources. Their text belongs in the relevant UI. A translation provider may receive text covered by the player's translation settings. A lyrics lookup may share track metadata. Neither operation authorizes sharing the rest of the chat history or local media paths.

### HTTP, downloads and privacy

The browser, map and vote previews, changelog, asset catalog, shared gunpacks and updater use network requests for different purposes. A name supplied by a game server should select content only within the relevant service. Redirects and retries must preserve the intended destination policy and keep credentials scoped to their original service. A user-configured local endpoint is a deliberate exception for that feature alone.

Incomplete downloads should never replace known-good cached content. Public metadata, locally generated receipts and downloaded files have different purposes. A cache entry from one provider should not silently become trusted by another. Translation keys, indicator secrets, room codes and server passwords should stay out of unrelated requests, public presence, notifications, diagnostic logs and recordings.

### Persistence, updates and platform integration

Storage covers downloaded content, caches, SQLite data, favorites, profiles, presets, scripts, themes and key bindings. Files saved automatically must stay in the intended storage area. Data from a server or catalog must not become a startup script, executable, configuration preset or an instruction to overwrite another file. Explicit execution of a trusted local Tater script or configuration is an intended capability.

The updater selects a release from the BestClient GitHub project and hands an archive to a platform helper. Only the intended release for the selected platform may replace installation files. Staging, backup, rollback and relaunch must preserve user data and unrelated files, including on failure. The Linux helper handles tar.xz archives and the Windows helper handles ZIP files. Local server startup, browser launches, file dialogs and clipboard operations must retain the user's chosen arguments and destinations.

### Shared implementation concerns

Many features use worker jobs, HTTP callbacks, Rust and C++ interfaces, audio threads and a separate rendering thread. Results belong to the request, object and session that created them. Cancellation, disabling a feature, a device change or shutdown must not let late results access released resources, resume data sharing or overwrite newer state. For example, a thumbnail requested for a vote on the previous server should never appear as the current vote's preview.

## Build and regression tests

The Linux image builds the graphical client with debug information and frame pointers. From `/src`, run `cmake --build build --target run_tests` for the C++ and Rust suites. `build/testrunner` is the C++ test executable. Existing tests in `src/test/` cover networking, snapshots, datafiles, the server browser, editor operations, training maps and demo editing, among other areas.

The client is `build/DDNet`. The image also builds `build/DDNet-Server`, `build/bestclient-updater` and the project tools. A graphical session, microphone, GPU, external services and real accounts are not assumed to be available. Use offline fixtures and disposable local data. Keep real credentials, production servers, other players and third-party services outside testing. Platform-specific behavior on Windows, macOS and mobile requires separate confirmation.

## Severity guidance

Assess the demonstrated effect, who controls the input, what the player must do and whether the effect persists. Distinguish automatic processing while browsing, joining a server, opening a shared file, enabling an optional integration and deliberately running trusted code.

| Severity | Typical impact |
| --- | --- |
| Critical | A remote party gains the ability to execute arbitrary code as the player through ordinary client use, or can substitute an executable during a trusted update. |
| High | Disclosure of usable credentials or private microphone audio, loss of unrelated user files, or a confirmed memory safety failure with serious integrity or confidentiality consequences. |
| Medium | A repeatable client crash, hang, loss of unsaved work or resource exhaustion triggered by another party or by opening shared content. Persistence across restarts or broad impact can raise severity. |
| Low | Limited unintended disclosure or disruption with narrow scope and straightforward recovery. |

A server disconnecting its own clients, normal gameplay disagreements, cosmetic glitches and local changes a user deliberately makes to their own installation are generally outside this model. Include shared server, tool or third-party code when it affects the client or its shipped helpers. Independent backend deployments, release account compromise and unrelated upstream issues are outside the scope of this repository.
