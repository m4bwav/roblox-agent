# Research: roblox-agent-cloud

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: Roblox Open Cloud for agents (Luau Execution, engine tests, place versions, keys and limits). Tier `fast`. Last refresh 2026-12-22; next due per `evergreen.json`.

## Current understanding

- Luau Execution is labeled STABLE. Create: `POST /cloud/v2/universes/{u}/places/{p}[/versions/{v}]/luau-execution-session-tasks` with `script`, optional `timeout` (default 5 minutes), `binaryInput`, `enableBinaryOutput`. The response's `path` is polled with `GET /cloud/v2/{path}`; `state` is QUEUED, PROCESSING, COMPLETE, FAILED or CANCELLED; `output.results` holds return values; `GET /cloud/v2/{path}/logs` returns `luauExecutionSessionTaskLogs` with `messages` or `structuredMessages`. Limits: 5-minute runtime, 4 MB script and results, 450 KB logs, 10 concurrent tasks per place, 5 creations a minute per key owner, 200 gets a minute, 45 log reads a minute, task data kept 24 hours. On top of these comes an hourly creation limit per account that the docs do not name (R-20261222-1). Scopes `universe.place.luau-execution-session:write` and `:read`.
- Place versions: `POST /universes/v1/{universeId}/places/{placeId}/versions?versionType=Saved|Published`, `Content-Type: application/octet-stream` (rbxl) or `application/xml` (rbxlx), scope universe-places write, returns `{"versionNumber": n}`. BETA, and still in `openapi.json` on 2026-12-22 without a deprecation note, but Roblox's publishing guide has described the Assets API instead since 2026-11-06 (R-20261222-2). Does not update EditableImage, EditableMesh, PartOperation, SurfaceAppearance or BaseWrap.
- Engine tests: Jest Roblox (Roblox/jest-roblox, 3.21.0 since 2026-11-09) runs inside Roblox, including through Luau Execution; runners jest-roblox-cli 0.5.0 (`@isentinel/jest-roblox`, needs Jest Roblox 3.21 and Node 26; Open Cloud, attached-Studio and headless-Studio backends, agent and JSON output) and Roblox/rocale-cli 0.1.3; GitHub actions thegamerbay/roblox-luau-execution-action and grand-hawk/action-roblox-luau-execution. rbxcloud 0.17.0 (2025-03) is quiet but works.
- 2026 changes: Analytics, Events, Experiments and Thumbnails APIs (2026-08-24), Transaction Refunded webhook (2026-09-23), unified data store budget and 500 MB plus 1 MB per lifetime player storage (2026-07-29); cookie and unauthenticated web API limits for six services drop sharply after 2026-10-19; thumbnails return 200 with an `error` object instead of 503 from 2026-10-26; Game Server API beta and weekly change pages (2026-12-17); Studio's MCP route also covers badges and other legacy scopes (2026-12-03). Machine-readable docs: `/docs/cloud/openapi.json` and `/docs/cloud/llms.txt`.
- rbx_cloud.py (this skill) passes eight tests against a fake Open Cloud server, and ran against the real API on 2026-10-11 (R-20261011-1): `output.results` is a JSON array of the return values (tables become objects or arrays), logs come back as `messages`, a script error gives `state: FAILED` with `error.code: SCRIPT_ERROR`, Saved upload returns a `versionNumber`, and Jest Roblox 3.20.1 passed through run-jest.luau once the test place set `LoadStringEnabled`.

## Open questions

- Uploading through the Assets API is untested with a live key, so `rbx_cloud.py publish` still sends the place-version request. When does Roblox switch that endpoint off?
- Is the hourly creation limit intended, and how high is it? Asked in DevForum 4890044 on 2026-12-16; no staff answer by 2026-12-22.
- What does the roadmap's "Unified agentic permission" (Assistant, MCP, plugins and Luau Execution) change for keys and scopes?

## Search plan

Subject:

- `https://create.roblox.com/docs/cloud/reference/features/luau-execution.md`, `https://create.roblox.com/docs/cloud/guides/usage-place-publishing.md` (each page has a `last_updated` line), and the change list of a feature at `.../features/<feature>/updates.md`
- `gh api "repos/Roblox/creator-docs/commits?since=<last_checked>&path=content/en-us/cloud"` for what changed in the guides; then `openapi.json` of the commit at `last_checked` against today's, compared by a script (6 MB each: paths, stability labels, scopes, limits)
- weekly changes: `https://create.roblox.com/docs/cloud/updates/<Monday>.md` (the newest one can still answer 404)
- `https://devforum.roblox.com/c/updates/announcements/36.json` since `last_checked`, then the open threads below: 4890044 (hourly limit), 5037082 (SerializeValue), 5032757 (release channel). Read `/t/<id>.json` with the staff flag; the forum's search answers 429 after a few quick calls.

Tooling:

- `gh release list` for christopher-buss/jest-roblox-cli, Roblox/rocale-cli, Sleitnick/rbxcloud; Roblox/jest-roblox README version
- `path:SKILL.md "open cloud" roblox` and `path:SKILL.md "luau-execution"` on GitHub; `https://skills.sh/api/search?q=roblox%20open%20cloud`
- Supersession: `"luau execution" roblox deprecated OR v3 <year>`

Practice:

- `gh search code "luau-execution-session-tasks" --extension yml` (CI usage); DevForum `search.json?q=luau%20execution`

Testing:

- this repository's fake-server tests; jest-roblox-cli's agent formatter output as an evidence format; Roblox/open-game-eval's Open Cloud harness

Best sources: Roblox Open Cloud docs (`.md` and openapi.json), DevForum Announcements, the runners' repositories. Noisy: third-party API wrappers' READMEs that lag the docs.

## Findings log

### R-20261222-4 · 2026-12-22 · Runner 0.5.0, Jest Roblox 3.21, staff on CI
- track: tooling, practice, testing · magnitude: 0.2 · applied: C-20261222-1
- Tooling: jest-roblox-cli 0.5.0 (2026-12-20) needs Jest Roblox 3.21 and Node 26. It remembers a refusal for the hourly limit (exit code 3, no new task until the limit ends), has a `studio-mcp` backend that runs the tests in headless Studio, and ships an agent skill. Jest Roblox 3.21.0 (2026-11-09, on Wally a day later) supports string requires through `ScriptService:ResolveModulePath`; its README still pins 3.20.0. rocale-cli is at 0.1.3 (2026-04-13). rbxcloud has had no release since 2025-03. Roblox/place-ci-cd-demo, which the docs still cite, is archived (last push 2024-09-17).
- Practice: staff name Luau Execution as the infrastructure for CI/CD, and StudioTestService with StudioDeviceSimulatorService for end-to-end tests (2026-12-14). Leads from users: a task runs on the release channel of the key owner's account, seen after the owner joined an early access program (5032757, 2026-12-15, no staff answer); `SerializationService:SerializeValue` fails in Luau Execution although the same engine version runs it in Studio (5037082; staff on 2026-12-18: the fix waits for its rollout). Hacker News has nothing new; Reddit answered 404 to the feed, so it is not read.
- Testing: the fake server now answers one universe with a 429 and a `retry-after` header. The new test fails on the script without the change and passes with it.
- Sources: https://github.com/christopher-buss/jest-roblox-cli/releases/tag/v0.5.0 , https://github.com/Roblox/jest-roblox/releases , https://github.com/Roblox/rocale-cli/releases , https://devforum.roblox.com/t/5027773/106 , https://devforum.roblox.com/t/5032757 , https://devforum.roblox.com/t/5037082

### R-20261222-3 · 2026-12-22 · What the Studio route can grant, key expiry, Game Server API details, size of the spec
- track: subject · magnitude: 0.3 · applied: C-20261222-1
- Studio's MCP route: badges and other legacy scopes can be granted since 2026-12-03, and new scopes appear in MCP Permissions as they are released. The docs page (updated 2026-12-18) lists what cannot be granted: `universe-datastores.control:*`, `universe-datastores.objects:create` and analytics alerts. Step 1 still said that badges and legacy scopes need a key.
- API keys: a key that nobody used or edited for 60 days expires by itself.
- Game Server API: 1 start a second and 12 a minute, 45 other calls a minute; a 404 in the first seconds after a start is normal; a Team Create server needs a key owned by a user, and the scopes on that key count inside its tasks (Open Cloud calls through `HttpService`, and `SavePlaceAsync`; more engine calls will follow).
- Spec on 2026-12-22: 1,251 operations, of which 700 EXPERIMENTAL, 168 BETA, 65 STABLE and 318 without a label. Between the copies of 2026-12-18 and 2026-12-22 there are 80 new operations, none removed, 72 changed, and none of them in Luau Execution, place versions or the Game Server API. The change page of 2026-12-21 is not published yet.
- Sources: https://devforum.roblox.com/t/5014640 , https://create.roblox.com/docs/studio/mcp-open-cloud , https://create.roblox.com/docs/cloud/auth/api-keys , https://devforum.roblox.com/t/5035788 , https://create.roblox.com/docs/cloud/openapi.json

### R-20261222-2 · 2026-12-22 · The publishing guide moved to the Assets API
- track: subject · magnitude: 0.4 · applied: C-20261222-1
- Since 2026-11-06 the guide sends `PATCH /assets/v1/assets/{placeId}` and polls `/assets/v1/operations/{operationId}`; since 2026-11-25 it says that the publish permission needs a key owned by a user. The older `POST /universes/v1/{u}/places/{p}/versions` stays in `openapi.json` (BETA, `universe-places:write`, 30 a minute) without a deprecation note.
- Recipe for moving `rbx_cloud.py publish` (from Rojo 7.8.1, `src/web/external.rs`): the `request` part is JSON with `assetId` as a string and `published` set; the `fileContent` part has the MIME type `model/x-rbxl` and needs a file name; poll for up to 5 minutes. Test it with a live key and a Saved upload first.
- `rojo upload` publishes live unless `--skip-publish` is given, takes the key only as `--api-key`, and otherwise uses the login cookie it finds.
- Do not use the path `/cloud/v2/universes/{u}/places/{p}/versions`: `llms.txt` shows it for publishing, `openapi.json` does not have it. Lead, not read in full: a .rbxlx built by Rojo and published over Open Cloud lost its character controls, the .rbxl worked (4978628).
- Sources: https://create.roblox.com/docs/cloud/guides/usage-place-publishing , https://create.roblox.com/docs/cloud/openapi.json , https://github.com/rojo-rbx/rojo/blob/v7.8.1/src/web/external.rs , https://devforum.roblox.com/t/4978628

### R-20261222-1 · 2026-12-22 · The hourly limit on task creation is real
- track: subject · magnitude: 0.5 · applied: C-20261222-1
- One developer measured about 30 creations in 60 minutes on 2026-09-23. Staff wrote "We fixed the issue" on 2026-10-06, and 70 creations then passed. That is why the 40 creations of 2026-10-11 (R-20261011-1) passed: the probe ran five days after the fix. The limit was back on 2026-10-26, and on 2026-12-16 the same account got about 6 in a rolling hour.
- The refusal: HTTP 429, `RESOURCE_EXHAUSTED`, "Luau task creation rate limit exceeded. Retry after the indicated delay.", a `retry-after` header of up to about 3,500 seconds, while `x-ratelimit-remaining` still shows quota. It counts for all keys, universes and places of the account, ends about 60 minutes after the first creation, and requests in between do not extend it.
- Every number comes from one account. No staff answer since it came back.
- Source: https://devforum.roblox.com/t/4890044

### R-20261218-1 · 2026-12-18 · Game Server API beta, 350+ Open Cloud endpoints, Luau asset creation
- track: subject, tooling, practice, testing · magnitude: 0.5 · applied: C-20261218-1
- Staff 2026-12-17 (DevForum 5035788): Game Server API beta starts Team Test (max 5/place) or Team Create (1/place) servers without Studio, runs Luau, returns results and logs, idles out after 3 min; Team Create tasks forward key scopes. Staff 2026-12-17 (5035761): 350+ new endpoints across 20+ categories since 2026-10, weekly Open Cloud release notes; x-api-key length bug patched 12-18. Staff 2026-12-16 (5035325): CreateAssetAsync/CreateAssetVersionAsync/CreatePlatformContentAsync available in Open Cloud Luau Execution. Also: Memory Stores hash map (12-09). Tooling: jest-roblox-cli v0.4.11, v0.4.12 (patches). Practice: nothing new. Testing: nothing new.
- Sources: https://devforum.roblox.com/t/5035788 , https://devforum.roblox.com/t/5035761 , https://devforum.roblox.com/t/5035325

### R-20261115-1 · 2026-11-15 · Studio MCP `open_cloud_invoke`: Open Cloud without an API key
- track: subject, tooling · magnitude: 0.6 · applied: C-20261115-1
- Studio's built-in MCP server calls Open Cloud with Studio's auth (published game, manage rights, per-user per-game permission levels, approved upload folders, permanent uploads); three Roblox skills ship with it. Also leads, unconfirmed: Analytics Query API beta and Ads Manager API test on Open Cloud (DevForum). Testing: nothing new.
- Sources: https://create.roblox.com/docs/studio/mcp-open-cloud (docs, updated 2026-11-14); announced about 2026-11-04 (secondary: gamineai.com).

### R-20261030-1 · 2026-10-30 · Quiet refresh
- Subject: luau-execution endpoints still STABLE in the docs; no Open Cloud announcement since 10-10; DevForum lead 4965973 (GetFriendsAsync privacy via headless execution, user report, not a skill change). Tooling: jest-roblox-cli v0.4.8..v0.4.10 (patch releases), rbxcloud unchanged since 2025-03. Practice: nothing new. Testing: nothing new. magnitude 0.1.

### R-20261011-1 · 2026-10-11 · Live run: Luau Execution, Saved upload and Jest Roblox against a real test place
- Source: live runs with a scoped key on a private test experience (universe and place ids in the private sidecar), rbx_cloud.py from this skill; Wally index for package names.
- Results: `[42, "text", true, {parts, list, version}]` came back as typed JSON; `print` and `warn` lines both in `logs`; engine 0.742. A script `error()` gave `FAILED`, `{code: SCRIPT_ERROR, message: "TaskScript:2: ..."}` and the stack in the logs. Saved uploads returned versions 4 and 5.
- Upload refused with HTTP 409 "Server is busy and unable to process your upload request" twice, 90 seconds apart, while Studio had the place open; accepted at once after Studio closed it.
- Jest Roblox: Wally publishes 3.20.x only as `roblox/jest` and `roblox/jest-globals` (`jsdotlua/jest` stops at 3.10.0). Without `ServerScriptService.LoadStringEnabled` every suite fails with "loadstring() is not available" and Jest reports 0 tests; with it, 2 of 2 passed. run-jest.luau now counts failed suites.
- Rate: 40 task creations at one per 15 seconds, all accepted (44 that day); the DevForum "about 30 an hour" lead did not reproduce.
- Magnitude: 0.2 (procedure fixes in Step 3 and Step 4; no API change; written as 2 until 2026-12-22)

### R-20261010-4 · 2026-10-10 · Testing: fake-server tests for rbx_cloud.py
- summary: A local HTTP server reproduces create, poll (PROCESSING then COMPLETE), logs, a 401 for a wrong key and a place upload; the script passes, never prints the key, and refuses Published without `--yes`. Live API run still owed.
- track: testing
- sources: tests/test_scripts.py in this repository
- magnitude: n/a (initial)
- applied: C-20261010-1

### R-20261010-3 · 2026-10-10 · Practice: engine tests in CI go through Luau Execution
- summary: Real repositories that test against the engine build a test place, upload it as a version, and run a Jest entry script through Luau Execution; jest-roblox-cli and rocale-cli wrap this. A dedicated test place and a scoped key are the norm.
- track: practice
- sources: https://github.com/christopher-buss/jest-roblox-cli, https://github.com/Roblox/rocale-cli, https://github.com/Roblox/jest-roblox
- magnitude: n/a (initial)
- applied: C-20261010-1

### R-20261010-2 · 2026-10-10 · Subject: 2026 Open Cloud changes and the 2026-10-19 web API limits
- summary: New analytics and events APIs, the refund webhook, the unified data store budget, and the cut to cookie-based web API limits after 2026-10-19 (Open Cloud unchanged).
- track: subject
- sources: https://devforum.roblox.com/c/updates/announcements/36, https://create.roblox.com/docs/cloud/llms.txt
- magnitude: n/a (initial)
- applied: C-20261010-1

### R-20261010-1 · 2026-10-10 · Subject: Luau Execution and place-version endpoints
- summary: Endpoints, body fields, states, logs shape, limits and scopes as above; place versions endpoint and its instance-type exclusions.
- track: subject
- sources: https://create.roblox.com/docs/cloud/reference/features/luau-execution, https://create.roblox.com/docs/cloud/guides/usage-place-publishing
- magnitude: n/a (initial)
- applied: C-20261010-1
