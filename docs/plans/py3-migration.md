# chimera-t80stelops → chimera-telops: Python 3.13 migration plan

*Draft 2026-07-28. Written against `origin/lna` (the OPD-40 line), chimera
`upstream/master` @ `22eaf33`, chimera-supervisor `master` @ `6c88696`,
chimera-template @ `9b7774d`. Refreshed 2026-12-11 against chimera master
`c7e6f0a` and chimera-supervisor `fd877fa`: the core PRs it tracked have all
landed or closed (§5.2), and `RobObs.status()` is chimera-robobs #12 (§5.3).*

**Status: awaiting approval. No code has been written.**

---

## 1. What this is

The `lna` branch of `chimera-t80stelops` is the OPD-40 (LNA 40 cm) telops
page: a chimera controller that polls every instrument in the system into a
dict, a `bottle` webserver that serves that dict as JSON, and a static
jQuery page that renders it. It is Python 2, uses the pre-`py3` chimera API
(`getManager()`, `chimera.core.callback`, `Manager(ip, port)`, `WSValue`),
and imports chimera-supervisor internals directly. It has never run against
current chimera.

`chimera-webadmin` is in the same state — Python 2 (`except X, e:`),
CherryPy, its own port — and is folded into this work.

This plan brings both to Python 3.13, the current chimera API, and the
`chimera-template` (cruft) layout, following the procedure in
`chimera-template/.claude/skills/migrate-chimera-plugin/SKILL.md` and the
worked example of `chimera-lna`.

### Decisions taken (2026-07-28)

| Decision | Choice |
|---|---|
| Repo identity | **Rename on GitHub**: `chimera-t80stelops` → `chimera-telops`, package `chimera_telops`, class `Telops`. History and issue/PR refs follow the rename; the old URL redirects. |
| Data path | **Hybrid**: port the existing poller first so OPD-40 gets a working page independent of upstream work; migrate to the `status()` APIs of `lna40/docs/STATUS_UI_PLAN.md` in a documented second phase. |
| Web stack | **FastAPI + uvicorn**, front end rewritten dependency-free (no jQuery, no VirtualSky submodule, no dead i18n). |
| chimera-webadmin | **Folded into telops** as authenticated control endpoints; `chimera-webadmin` gets a `legacy` branch and is archived. |

---

## 2. Architecture critique

The user asked for this explicitly. Everything below is a defect or a
liability in the code as it stands on `origin/lna`, not a style preference.

### 2.1 Wrong or broken today

1. **`ConnectionException` NameError.** `t80stelops.py` guards the pymodbus
   import with `except ImportError: pass`, leaving the name undefined — but
   `except ConnectionException:` in the fan loop is *evaluated* whenever a
   fan raises anything. On a host without pymodbus (i.e. OPD-40) the first
   fan error becomes a `NameError`, not a skipped fan. Fix: bind
   `ConnectionException = Exception` in the fallback branch, as the
   migration skill prescribes for `com_error`.
2. **`os.system` with `.format()` interpolation** in
   `scripts/chimera-t80srrdupdate`: values read off instrument proxies are
   interpolated into a shell string. Any sensor returning a string with a
   shell metacharacter executes it. It also `print`s the command (py2
   syntax) and wraps everything in bare `except:`.
3. **`os.popen("ls -t ~/.chimera/autofocus-*/*png")`** in the CLI script to
   find the latest autofocus plot: shells out, hardcodes `~/.chimera`, and
   `IndexError`s (500) when no plot exists. OPD-40 writes plots under
   `/home/astro/lna40/plots`. Replace with `glob` over a configured path.
4. **`/tasca/<file>` proxies an arbitrary configured URL** through the
   telops process and re-serves it as `image/png`. It exists to dodge
   mixed-content on one CTIO host and is an open relay in miniature. Drop
   it; if a mirror is genuinely needed it should be an explicit,
   allowlisted fetch with a timeout (the current `requests.get` has none).
5. **Data is up to 5 minutes stale while looking live.** `query_delay`
   defaults to 300 s; the browser refetches every 10 s. The red-if-older-
   than-20-min rule then hides the gap.
6. **`except AttributeError: pass` around nearly every instrument call.**
   This is exactly the mask that would swallow a camelCase→snake_case
   regression: after the port, a wrong method name renders as a silently
   missing field. Replace with `ChimeraObject.features(<Interface>)` /
   explicit capability checks, and log at debug when a capability is absent.
7. **`html/telops.json` vs the `/telops` endpoint.** `query_data.js` fetches
   `telops.json`; the server serves `/telops`. It only works because of a
   deployment-side rewrite that is not in this repo. `data_old.json` and
   `telops_data.json` are dead.
8. **Staleness is computed in JS** by string-concatenating `" UTC"` onto a
   naive timestamp and `Date.parse`-ing it. The server should emit
   ISO-8601 with an offset plus an explicit `age_seconds` per block.

### 2.2 Outdated libraries and dead weight

| Thing | Problem | Plan |
|---|---|---|
| `bottle` | single-file WSGI toolkit; `run()` blocks the calling thread with no shutdown hook, so `__stop__` cannot stop it cleanly | FastAPI + uvicorn (`Server.should_exit`) |
| `CherryPy` (webadmin) | second web stack, second port, for three buttons | folded into the FastAPI app |
| jQuery 1.9.1 (2013) | known XSS CVEs in `$()`/`.html()`; used only for `getJSON` + `.text()` | `fetch()` + `textContent` |
| VirtualSky git submodule | submodule pinned to a third-party repo, assets pulled from `lcogt.net` over plain http | drop; vendor Aladin Lite v3 **only if** a sky view is actually wanted (see open questions) |
| `suncalc.js`, `sidereal_clock.js` | duplicate what `chimera.core.site` already computes server-side (`sun_altitude()`, `sun_azimuth()`, `is_dusk()` all landed upstream) | serve sun/night values from `Site` |
| `html/lang/*` (8 languages) | `master.json`, `ar/cs/es/fr/pt/en` — only pt/en were ever wired up | delete |
| `rrdtool` + cron scripts | external binary, cron, shell-string updates, PNG round-trip | see §6 |
| `distutils` `setup.py` | removed from the stdlib in 3.12 | hatchling via cruft |
| `pymodbus` (T80S fans) | 2.x import paths; no fans at OPD-40 | optional extra, guarded import |

### 2.3 Coupling that should be inverted

- `from chimera_supervisor.controllers.status import InstrumentOperationFlag`
  makes chimera-supervisor a hard **import** dependency of telops. That
  module no longer exists (it is `chimera_supervisor.core.flags` now), and
  the remote methods it used (`getInstrumentList`, `getFlag`,
  `getInstrumentKey`) have no current equivalent: today's supervisor exposes
  `get_flag()` (returns a plain `str`), `items()`, `manual_items()` and
  `status_summary()` (a human-readable string). Telops should talk to the
  supervisor **only over the bus, in strings** — which requires a small
  upstream addition (§5.1).
- `Manager(local_manager_ip, local_manager_port)` — constructing a second
  Manager inside a controller to receive callbacks. Gone. A controller now
  subscribes with `me = self.get_proxy(); proxy.event += me._handler`.

---

## 3. API transform map (verified against current core, not guessed)

Every row below was checked in `chimera/src/chimera/`. Anything not listed
must be re-verified before use — do not invent methods.

### Core

| Legacy | Current |
|---|---|
| `self.getManager().getProxy(loc)` | `self.get_proxy(loc)` (`getManager()` is gone) |
| `Manager(ip, port)` + `@callback` | gone. `chimera.core.callback` is deleted. Subscribe with `me = self.get_proxy()`, then `proxy.event_name += me._handler` (see `chimera_supervisor/controllers/supervisor.py:_connect_telescope_events`) |
| `self.setHz(1./delay)` | `self.set_hz(...)` |
| `datetime.datetime.utcnow()` | `datetime.datetime.now(datetime.UTC)` |
| cross-host `"host:port/Class/name"` | still supported — `parse_url` accepts `tcp://host:port/Class/name` and a bare path resolves on the local bus |

### Telescope

| Legacy | Current | Note |
|---|---|---|
| `getPositionRaDec()` → `Position` | `get_position_ra_dec()` → `tuple[float, float]` | **RA in hours, Dec in degrees.** `pos.ra.D` becomes `ra_hours * 15`; there is no `Position` object on the wire any more |
| `isTracking()` | `is_tracking()` | |
| `isCoverOpen()` | `is_cover_open()` | `TelescopeCover` mixin |
| `getSensors()` | **does not exist in core** | T80S/Astelco-only. At OPD-40 the OTA temperatures come from `/PWIOTA/pwi`; the telops "telescope temperatures" panel must read that object, not `get_sensors()` |
| — | `get_pier_side()` | in core since #281 (§5.2), on the `TelescopePier` mixin: gate the row on `features("TelescopePier")` |

### Dome

`getAz()`→`get_az()` (float), `getMode()`→`get_mode()` (`Mode` enum),
`isSlitOpen()`→`is_slit_open()`, `isFlapOpen()`→`is_flap_open()`.
`DomeWindScreen` (in core since #267) adds a windscreen position worth a panel
row; gate it on `features("DomeWindScreen")`, as core's `chimera-dome` does.

### Weather station — the biggest change

`WSValue` is **removed**. Methods return plain floats in canonical units:

```python
# legacy
aux = ws.temperature(); val = "%.2f %s" % (aux.value, aux.unit); t = aux.time
# current
val   = ws.temperature()                    # float, deg_C
unit  = ws.get_units("temperature")         # "deg_C"
stamp = ws.get_last_measurement_time()      # "2026-07-28T21:46:41.896" (FITS)
```

`okToOpen()` → `is_safe_to_open()` (`WeatherSafety`). Seeing monitors are
the same interface family (`WeatherSeeing`: `seeing`, `seeing_at_zenith`,
`airmass`, `flux`) — the separate seeing-monitor branch in the poller
collapses into the weather branch, keyed by capability.

### Scheduler (core controller)

`state()`, `current_program()`, `current_action()` all still exist, but
since `22eaf33` **`current_program()` returns a JSON-safe dict**, not a
SQLAlchemy row — `current_program.name` becomes `current_program["name"]`,
and `None` when idle. Events: `program_begin(program_id)`,
`program_complete(program_id, status, message=None)`,
`action_begin(action_id, message)`, `state_changed(new_state, old_state)`.
The legacy `SchedCallbacks` class disappears entirely: its two callbacks
become plain methods on the controller wired with `+=`.

### Camera

`getTemperature()`→`get_temperature()`. `getPressure()` is Apogee-specific
and has no QHY600 equivalent — capability-gate it, do not `except
AttributeError: pass`.

### Supervisor (chimera-supervisor 2.0)

| Legacy | Current |
|---|---|
| `from chimera_supervisor.controllers.status import InstrumentOperationFlag` | do not import; the module is `core.flags` and telops should not import the plugin at all |
| `supervisor.getInstrumentList()` | **no equivalent** — needs §5.1 |
| `supervisor.getFlag(i)` | `get_flag(i)` → `str` (`"ready"`, `"lock"`, …, lowercase now) |
| `supervisor.getInstrumentKey(i)` | **no equivalent** — needs §5.1 |
| — | `items()`, `manual_items()`, `status_summary()` (human string), `run_action(name)` |

Note the flag strings are now lowercase enum values; `query_data.js`'s
`startsWith("READY")` colouring must be rewritten against the new set
(`unset/ready/operating/close/lock/error`).

### webadmin

`runAction()` → `run_action()` (exists, returns `bool`). `except X, e:` →
`as e`. `SYSTEM_CONFIG_DIRECTORY` still lives in `chimera.core.constants`.

---

## 4. Target design

One plugin, one port, one web stack.

```
chimera-telops/
├── pyproject.toml            # hatchling, requires-python >=3.13, ruff N,I,UP,F
├── .cruft.json               # template link, enables `cruft update`
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/chimera_telops/
│   ├── controllers/telops.py     # ChimeraObject: polls, holds the snapshot
│   ├── web/app.py                # FastAPI app factory
│   ├── web/server.py             # uvicorn in a thread, stopped by __stop__
│   ├── web/static/               # index.html, telops.css, telops.js (no deps)
│   └── cli/telops.py             # ChimeraCLI entry point
└── tests/
```

**Controller.** `Telops(ChimeraObject)` keeps the poll loop (hybrid
decision), but:
- default `query_delay` drops from 300 s to 10 s (the poll is a handful of
  bus round-trips; 300 s only made sense when it wasn't);
- every block is capability-gated rather than exception-swallowed;
- the snapshot is a versioned, msgspec-safe dict —
  `{"schema": 1, "time_utc": ..., "blocks": {...}}` — with `age_seconds`
  computed **server-side** per block;
- it subscribes to scheduler events with `+=` for push-updated fields.

**Web layer.** FastAPI app, uvicorn `Server` run on a daemon thread and
stopped via `should_exit` in `__stop__` (the thing bottle could not do).
Endpoints:

| Route | Purpose |
|---|---|
| `GET /api/status` | the snapshot (this is `telops.json`, versioned) |
| `GET /api/events` | SSE stream, pushed on change — the page stops polling |
| `GET /` + `/static/*` | the page |
| `GET /api/plots/autofocus.png` | latest autofocus plot, `glob` over a configured dir |
| `GET /api/images/{name}` | allsky/webcam frames from a configured dir, extension-allowlisted |
| `POST /api/control/{action}` | **authenticated**; proxies `Supervisor.run_action()` (the webadmin fold) |

Static files are served from the package (`importlib.resources`), not from
a repo-relative `html/` — the current script's `root=` paths only work from
a source checkout.

**Front end.** One `index.html`, one `telops.js` (~200 lines of `fetch` +
`EventSource` + `textContent`), one stylesheet. Every external panel URL
(allsky, webcam, weather graphs, TASCA) becomes a **config key**, not a
hardcoded `http://200.131.64.x` literal — those are the reason the page
cannot ever be served over https today.

**Auth for control.** Read-only surface stays open on the LAN, matching
STATUS_UI_PLAN's "a read-only surface cannot wedge the night". The three
control actions require a shared token (config key, `Authorization:
Bearer`) and are refused unless a `supervisor` is configured. No new user
database, no session cookies.

---

## 5. Upstream work this depends on or touches

### 5.1 chimera-supervisor — new PR (blocking for the supervisor panel)

Add two bus-callable methods to `Supervisor`, mirroring what
`status_summary()` already assembles:

```python
def instruments(self) -> list[str]:        # self.store.instruments()
def status(self) -> dict:                  # {"schema":1,"time_utc":...,
                                           #  "flags":{name:{"flag":str,"keys":[str]}},
                                           #  "items":[...], "running": bool}
```

This is the smallest change that lets telops drop its cross-plugin import,
and it is the supervisor half of STATUS_UI_PLAN §1. Without it the
supervisor panel can only show `status_summary()` as preformatted text —
an acceptable interim, and what phase 1 will ship if the PR has not landed.

*2026-12-11: not opened yet. chimera-supervisor master (`fd877fa`) still
has `status_summary()` only.*

### 5.2 chimera PRs tracked in July: all landed or closed

| PR | Outcome | What it means for telops |
|---|---|---|
| [#281](https://github.com/astroufsc/chimera/pull/281) pier flip in `TelescopeBase` | merged 08-01 | `get_pier_side()` is on the `TelescopePier` mixin. The pier-side row stays capability-gated, now on the telescope's features rather than on an unmerged PR |
| [#267](https://github.com/astroufsc/chimera/pull/267) `DomeWindScreen` | merged 07-29 | the same for the wind-screen row: gate on `features("DomeWindScreen")` |
| [#280](https://github.com/astroufsc/chimera/pull/280) ordered CLI shutdown on ctrl-c | merged 07-29 | the bus now stays up until every object's `__stop__` has run. The `__stop__`-stops-uvicorn design must still be tested against that ordering |
| [#255](https://github.com/astroufsc/chimera/pull/255) scheduler correctness fixes | merged 07-29 | these are the scheduler state and program semantics the page renders |
| [#279](https://github.com/astroufsc/chimera/pull/279) scheduler aborts cleanly on shutdown | closed unmerged 07-29 | overlapped #255's `machine.py`/`executor.py` stop fixes, so the terminal state shown at shutdown is #255's |

None of them blocked phase 1, and nothing in core is pending for it now.

### 5.3 lna40/docs/STATUS_UI_PLAN.md

Telops **is** that plan's Phase 3 ("web panel"). The hybrid decision means:
telops ships its own poller now; when `RobObs.status()`,
`Scheduler.status()` and `status_changed` exist, the poller for those three
sources is deleted and telops subscribes instead. As of 2026-12-11,
`RobObs.status()` is [chimera-robobs #12](https://github.com/astroufsc/chimera-robobs/pull/12)
(open, deployed on OPD-40); `Scheduler.status()` and `status_changed` are not
in core yet (STATUS_UI_PLAN rollout steps 3–4). This plan should be
cross-referenced from STATUS_UI_PLAN §2 Phase 3 so the two do not diverge.

### 5.4 chimera-webadmin

Push `master` to `legacy`, then a final PR: README deprecation notice
pointing at chimera-telops, and archive the repo. No migration of its code
— 60 lines of CherryPy glue are cheaper to rewrite than to port.

---

## 6. The RRD question

`chimera-t80srrdupdate` / `chimera-t80srrdgraphs` / `rrdinit.sh` are a cron
+ `rrdtool` + PNG pipeline for telescope and outside temperatures, driven
by shell-string interpolation (§2.1.2) against **T80S hardcoded IPs**
(`192.168.30.10:7666/AstelcoTelescope/T80S`). None of it applies to OPD-40
as written.

Recommendation: **drop rrdtool.** Telops already polls the same numbers; a
~200-line addition stores them in a SQLite ring (one row per poll, capped
by age) and serves `GET /api/history?keys=...&hours=24` as JSON, which the
page plots on a `<canvas>`. That removes an external binary, two cron jobs,
a shell-injection surface and the PNG round trip, and it works for *any*
polled scalar rather than the six hardcoded ones.

The alternative — keep rrdtool, but drive it with an argv list instead of
`os.system` — is cheaper (one afternoon) but keeps the cron dependency and
does not generalise. **Flagged as an open question**; the plan assumes the
SQLite path and phases it late (phase 6) so it can be dropped without
affecting anything else.

---

## 7. Work plan

### Phase 0 — repo admin (½ day)

1. `git ls-remote origin refs/heads/legacy` — already present on
   `chimera-t80stelops`; confirm it points at the pre-migration tip and
   that it contains **both** `master` and `lna` history (it does not today:
   `lna` and `master` diverged at `5dca49a`, so push `lna` to
   `refs/heads/legacy-lna` before anything else).
2. `gh repo rename chimera-t80stelops chimera-telops` (astroufsc).
   Update local remotes; fix the SSH agent (`git ls-remote` currently fails
   with "signing failed for ED25519 … agent" — `gh` over https works, plain
   git push does not).
3. Fork/remote layout per the migration skill: `upstream` = astroufsc,
   `origin` = wschoenell.
4. Branch `py3` off `origin/lna` — **not `master`**. Verified: for
   `controllers/t80stelops.py`, `lna` is a strict superset of `master`
   (supervisors panel, scheduler program name, camera timestamp fix). The
   only thing `master` has that `lna` lacks is the seeing-monitor graph in
   `html/`, which the front-end rewrite reimplements anyway.

### Phase 1 — layout commit (½ day)

Pure renames, zero content change, per the skill's two-commit rule:
`uvx cruft create https://github.com/astroufsc/chimera-template` with
`project_slug=chimera-telops`, `package_name=chimera_telops`,
`include_instrument=no`, `include_controller=yes`; delete the stub module;
rsync the scaffold over the repo; `git rm setup.py .gitmodules`;
`git submodule deinit html/vs`; `git mv chimera_t80stelops src/chimera_telops`;
delete `html/lang/`, `html/data_old.json`, `html/telops_data.json`,
`html/jquery-*.js`, `html/suncalc.js`. **This plan file survives the
`git rm -r docs` step of the skill** — keep `docs/plans/`.

### Phase 2 — port the controller (1–2 days)

`t80stelops.py` → `src/chimera_telops/controllers/telops.py`, class
`Telops`. Apply §3 wholesale. Drop `SchedCallbacks`, `Manager`,
`local_manager_ip/port`. Capability-gate every block. Emit the versioned
snapshot. SPDX headers, ruff, pre-commit.

Acceptance: `uv run python -c "import chimera_telops"` with no chimera
running; `Telops()` constructs with no hardware and no bus.

### Phase 3 — web layer (2–3 days)

FastAPI app + uvicorn-in-a-thread + `__stop__` shutdown; `/api/status`,
`/api/events` (SSE), static mount, plot/image routes with `glob` and an
extension allowlist. Port `scripts/chimera-t80stelops` to
`src/chimera_telops/cli/telops.py` as a `[project.scripts]` entry point
using the current `ChimeraCLI` API (`add_parameters`, `add_controller`,
`@action` — all still present, snake_case now).

### Phase 4 — front end (2–3 days)

Rewrite `index.html` + `telops.js` + `telops.css` against `/api/status`,
driven by `EventSource`. Config-driven panel URLs. Per-block age rendering
from `age_seconds`. Flag colouring against the new lowercase flag set.

### Phase 5 — fold in webadmin (½ day)

`POST /api/control/{start,stop,pause}` → `Supervisor.run_action()`, bearer
token, control panel section in the page, refused when no supervisor is
configured. Then the chimera-webadmin `legacy` branch + archive PR.

### Phase 6 — history/plots, replacing RRD (1–2 days, optional)

Per §6. `git rm scripts/chimera-t80srrd*` and `scripts/rrdinit.sh`
regardless — they cannot run at OPD-40 as written.

### Phase 7 — tests + CI (1 day)

Following `chimera-lna` and core `test_telescope.py`: a real `Manager` on a
`Bus("tcp://127.0.0.1:<free port>")` with a `Site`, fake instruments from
`chimera.instruments.fake*`, `manager.add_class(Telops, ...)`, then assert
the snapshot shape. Web layer tested with `fastapi.testclient` against a
stubbed controller proxy. CI from the template workflow.

### Phase 8 — deploy (1 day)

1. zwo-nuc simulated twin first: add the repo to `lna40/docker-compose.yml`
   `additional_contexts` and the `Dockerfile`, add a `Telops` controller
   block to `chimera.simulated.config`.
2. Then opd-40: `scripts/update_opd40.sh` rsyncs working trees — commit
   before deploying (see `lna40/docs/DEPLOYED-VERSIONS.md` §"Read this
   before trusting the commits"). Add a controller block to
   `chimera.production.config` and record the new module in
   DEPLOYED-VERSIONS.md.
3. Bind to the LAN interface only. The page must not be reachable from the
   public internet with control endpoints enabled.

### Phase 9 — draft PR

`gh pr create --repo astroufsc/chimera-telops --base master --head
wschoenell:py3 --draft`, body per the skill: layout adoption, API port
summary, "Legacy Python 2 code is preserved on the `legacy` /
`legacy-lna` branches", exactly what was verified, and what was not tested
against real hardware. No AI attribution anywhere in the history.

**Total: roughly 9–14 working days**, of which phases 0–3 (≈4 days) already
produce a running, honest page on OPD-40.

---

## 8. Risks

| Risk | Mitigation |
|---|---|
| Supervisor panel blocked on the §5.1 PR | interim: render `status_summary()` as preformatted text; the panel upgrades in place |
| `get_sensors()` has no core equivalent; the telescope-temperatures panel is T80S-only | read `/PWIOTA/pwi` at OPD-40; keep the panel capability-gated so a T80S deployment can still supply it |
| uvicorn thread vs. chimera shutdown ordering (core #280, merged 07-29) | test `__stop__` explicitly against the ordering #280 put in core |
| Rename breaks anything pinning `chimera-t80stelops` | GitHub redirects the old URL; grep `lna40/` and `scripts/update_opd40.sh` for the old name as part of phase 0 |
| Deploy-by-rsync means "installed ≠ running" | commit before deploy; restart chimera explicitly and note it in DEPLOYED-VERSIONS.md |
| Broad `except` removal surfaces errors that were previously silent | intended — but expect the first night on OPD-40 to reveal real instrument-API gaps that the old page hid |

## 9. Out of scope, but noticed

`lna40/chimera.production.config` carries a **plaintext production Telegram
bot token** in a git-tracked file. Unrelated to this migration, but telops
will add another network surface on the same host, so it is worth rotating
the token and moving it to an env var / untracked include in the same
sweep.

## 10. Open questions

1. **Sky view.** Is the VirtualSky pointer widget actually used by
   observers, or was it decoration? If used, vendor Aladin Lite v3
   (self-hosted, no CDN — the current page pulls from `lcogt.net` over
   http). If not, dropping it removes a submodule and a whole rendering
   path.
2. **RRD replacement** (§6): SQLite ring + canvas, or keep rrdtool with a
   safe argv call?
3. **T80S support.** Does the migrated plugin still need to run at T80S
   (Astelco sensors, pymodbus fans, TASCA proxy), or is OPD-40 now the only
   deployment? If T80S is dead, three capability branches and the pymodbus
   optional dep disappear.
4. **Multi-manager.** The T80S deployment polled instruments across several
   hosts (`192.168.30.10:7666/…`). OPD-40 is single-host. Keep cross-host
   proxying (it still works) or simplify to the local bus?
5. **Control actions.** Beyond the webadmin three (start/stop/pause), should
   the panel expose `Supervisor.wakeup()` / `activate`/`deactivate` of
   checklist items — or does that belong to the Telegram bot only?
