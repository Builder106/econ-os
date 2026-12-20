# JOURNAL: EconOS

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-26: added heterogeneous agents, monetary shocks, and vectorized sweeps #feature #milestone

gave `MarketEnv` opt-in differences in consumer preferences, labor skills, and producer productivity, plus excess-demand price formation and one-shot `money` supply shocks (`shock money <pct>` in the shell and Policy panel). homogeneous mode stays default so old PPO checkpoints and v1 snapshot trials behave the exact same, and `cumulative_monetary_shock` keeps conservation checks adding up.

vectorized engine in `simulation/sweep.py` runs tax and monetary grids in contiguous NumPy arrays. on Linux ARM64 a 200-scenario, 100-step sweep ran 171.5x faster than the scalar loop (within 3.87e-12 numerically) :D

## 2026-11-12: vectorized the private tax sweeps #perf

the old sweep reran the baseline from scratch for every tax rate, spending almost all its time stepping separate envs one by one. switched it to advance scenarios in NumPy arrays while keeping the scalar trial as a reference.

turns out arithmetic order actually matters when balances get close to zero, changing it caused a visible Gini discrepancy at 100% tax rate, so tests cross-check both paths across seeds, rates, and unequal producer balances.

## 2026-10-23: switched the kernel image to CPU-only torch #decision

kernel Docker image had ballooned to 9.5 GB because the default PyPI torch wheel pulls in 4.1 GB of CUDA and Triton stuff, even tho we run PPO inference on CPU and none of our hosts even have a GPU :/

switched the `Dockerfile` to PyTorch's CPU index and moved `tinyscaler`'s compiler into a builder stage, knocked the runtime image down to 1.35 GB (and shrank the Linux test venv from 4.7 GB to under 1 GB). only catch is `pip-audit` skips `+cpu` torch builds with a warning.

## 2026-10-22: rebuilt the desktop as a tiling window manager #decision

rebuilt the floating-window UI as an i3/sway-style tiling desktop: panes share hairline borders with no gaps, numbered workspaces sit in a text bar, and a dmenu-style launcher opens apps or runs shell commands. tried three themes and went with "Temper" for its tempered-steel oxide palette and double engraved focus rule.

kept the WM in plain TypeScript (saving the container tree to local storage and validating on load) instead of dragging in a UI framework we'd have to keep in sync.

## 2026-10-22: used a binding mode instead of fighting browser shortcuts #decision

browsers and OSes already hog Super, Alt, Cmd, and most Ctrl-letter chords (pages can't override Ctrl+W, Ctrl+T, or Ctrl+N, and Alt opens menus or switches Firefox tabs on Linux).

went with an i3-style binding mode instead: hitting `` Ctrl+` `` drops you into `wm` mode, the bar lights up to show it, and single keys run actions until Escape. every action still has a mouse path in the bar or title bar, and the Keys pane reads off the same binding table as the handler.

## 2026-10-22: drew the live charts on a plain 2D canvas #decision

wage and price plots keep 500 ms ticks in a ring buffer and redraw each series as a polyline on a 2D canvas, keeps the whole desktop bundle around 23 KB gzipped without a charting library :) since the kernel doesn't send history on connect, the plot just starts from when you join instead of faking backfill.

## 2026-10-22: made Glaxnimate and Blender assets and worked around a renderer quirk #incident

built the icon sprite, mark, wordmark, and OG image in Glaxnimate, and rendered wallpapers from one Blender scene of an engine-turned plate.

first OG render dropped the mark's hatching because Glaxnimate's CLI renderer ignores `clip-path`, so i split the hatch lines into separate curve segments. also scoped the Vercel analytics script to the split-host build since the standalone kernel doesn't serve `/_vercel/insights/` and was throwing 404s.

## 2026-10-21: kept the browser Linux lab local for now #decision

built a v86 prototype that boots Linux in the browser and runs an `econos` guest command pulling the shared kernel export over a local proxy. worked in Chromium, Firefox, and WebKit, tho it pushed ~12 MiB of assets and ate ~600 MiB of RAM in Chromium without adding anything you can't already do in the desktop. leaving it out of the shipped UI until an experiment actually needs it and licensing is sorted out.

## 2026-10-21: verified the public snapshot export end to end #incident

got the section 2 kernel healthy and verified the hosted dashboard downloads a version 1 snapshot over public HTTPS.

on the first deploy check nginx was grabbing port 443 on every address and blocking Tailscale from binding its own address, so binding nginx to the LAN IP brought tailnet HTTPS back. also hit Chromium's local network access prompt on a tailnet-connected box cause tailnet DNS resolved the public hostname to a private IP, forcing the public relay address let us test live ticks without turning off that guard :/

## 2026-10-20: kept private tax trials off the shared kernel #decision

added a local runner that spins up two market instances from a saved snapshot and feeds both the same seeded action stream (one at the captured tax rate, one at a chosen rate) to track money drift. since it doesn't load live PPO checkpoints or restore pending shocks, it's a sensitivity check rather than an exact replay.

## 2026-10-20: stopped unfunded wages from creating money out of thin air #incident

saved-state tax trial turned up 3,752 extra units of money after 50 steps lol. turned out a broke producer could still pay its full wage bill, get its balance clamped to zero, and hand those phantom wages to consumers.

fixed producers to pay strictly out of their balance and current sales so consumer wages and taxes reflect what actually got paid.

## 2026-10-20: added a local comparison tool for saved runs #decision

built a local script that reads two version 1 exports off disk and diffs market state, metrics, agent balances, run IDs, and checkpoint hashes without touching the shared kernel. differences are descriptive since exports don't log per-step actions or RNG state.

## 2026-10-19: added versioned JSON snapshot downloads #decision

wired the Apps menu to download a versioned JSON snapshot from the shared kernel, grabbing current state, initial conditions, checkpoint digests, and admin changes from the run (resets start a new run ID).

## 2026-10-19: turned the shared economy into a draggable desktop #milestone

Market and Agents open as movable, resizable windows on the work surface now, with layouts saved to local storage and clamped when the viewport shrinks (phones fall back to one app at a time).

## 2026-10-19: split the desktop and browser Linux lab into separate tracks #decision

putting live data first made the economy way easier to read, tho it lost a bit of the OS vibe. split the roadmap into two tracks: bring back proper desktop behavior around the shared kernel, and test a browser Linux image on the side.

## 2026-10-19: fixed the skipped production deploy job in CI #incident

push went green in CI and Vercel still didn't deploy. turns out the deploy job depended on commit lint, which only runs on PRs, so the whole deploy step got skipped :( switched its dependencies to the secret scan and browser checks instead.

## 2026-10-19: put the live economy front and center on load #decision

changed the dashboard to open straight onto the wage/price plot next to the agent ledger, moving the shell, policy controls, and guide into separate windows. killed the fake timed boot sequence and first-visit guide since they hid the data and pretended we were connected before the WebSocket was even open.

## 2026-09-14: filtered non-critical Vercel Analytics 404s in live smoke tests #incident

scheduled `Live deployment smoke` job on `main` failed when production Vercel 404'd on `/_vercel/insights/script.js` and tripped the zero-console-error check in `e2e/live.spec.js`. filtered that route just like the local smoke test already did.

## 2026-09-07: verified the admin broadcast invariant with two local clients #decision

updated the dashboard smoke test to connect two local WebSocket clients and check that the server broadcasts admin events before sending the command ack, tests the shared-kernel contract locally without needing a live server.

## 2026-07-24: added UBI treasury redistribution and Real GDP / CPI analytics #feature #milestone

added Universal Basic Income redistribution plus live macro metrics for CPI, Real GDP, and Lorenz curve quantiles. admins can type `redistribute` in the Fed shell to split accumulated income tax from `env.treasury` evenly across active consumers without breaking closed-loop money conservation :)

## 2026-05-10: missing models/ copy hid behind a silent PPO fallback #incident

even after the trained PPO zip files landed in the repo and i rebuilt the container, `/healthz` kept reporting `policies_loaded: false`. turns out the `Dockerfile` copied `simulation/`, `server/`, and `dashboard/`, completely forgetting `models/`.

so `/app/models/` didn't exist inside the container, `kernel.py:_try_load_ppo()` caught `FileNotFoundError`, returned `None`, and silently fell back to random actions while the dashboard kept ticking like nothing was wrong :/ added `COPY models/ models/`.

## 2026-05-10: trained PPO policies against frozen counterparties #decision

checked in trained consumer and producer checkpoints (10K and 5K timesteps) so the live kernel runs real inference.

catch is `train.py` trains each role alone via `MarketGymEnv(agent_filter=...)`, meaning the consumer learns against frozen wages and prices and the producer learns against zero demand. they haven't trained against each other yet, so calling this "MARL" comes with an asterisk until joint training is wired up.

## 2026-05-10: tried three tunnels in one day before settling on Tailscale Funnel #pivot

needed a free, browser-trusted HTTPS endpoint on Oracle Always Free for the backend. Caddy + Let's Encrypt choked because DuckDNS nameservers kept returning SERVFAIL to Let's Encrypt's secondary validators, eventually tripping the staging fallback.

Cloudflare Tunnel worked over outbound connections, except it needs a domain already on Cloudflare DNS so there's no free static URL. ended up using Tailscale Funnel for a permanent `https://<host>.<tailnet>.ts.net` URL with managed certs and zero inbound ports, keeping the kernel bound to `127.0.0.1:8000`.

## 2026-05-10: made single-writer-per-WebSocket the core concurrency rule #decision

kernel runs one `MarketEnv` per process on a 500 ms asyncio tick loop and fans updates out to per-subscriber broadcast queues. each `/ws` connection has one writer: receive loop pushes acks onto the same queue as kernel ticks, and only the send loop writes to the socket, avoids interleaved frames without locks.

reconnects use exponential backoff and drop admin privileges so you have to re-auth after a disconnect.

## 2026-05-10: made unset ADMIN_TOKEN fail closed #decision

split the dispatcher into public verbs (`help`, `who`, `gini`, `inspect`, `top`, `sudo`) and admin verbs (`pause`, `resume`, `tax`, `shock`, `reset`), gated behind `sudo <token>` using `ADMIN_TOKEN`. if `ADMIN_TOKEN` isn't set, admin access is flatly denied so an empty env var can never open up the kernel. shell echoes mask the token and analytics only log the verb.

## 2026-05-10: wired up the shared-kernel broadcast loop #milestone

hooked the dashboard up to the live kernel so an admin running `tax 25` in the shell changes the running economy and shows up on every other viewer's Macro Monitor in one tick. that loop is what makes EconOS a shared economy instead of N separate sims :)

## 2026-05-10: replaced Vercel Bounce Rate with custom SPA events #decision

added Vercel Analytics via the static `window.va` stub and `/_vercel/insights/script.js` path. Bounce Rate is useless for a SPA since every visit logs one pageview and counts as a bounce, so i added custom engagement events instead (all guarded on `typeof window.va === 'function'` so ad blockers don't crash the page).

## 2026-05-10: fixed bare pytest failing on missing sys.path #incident

running `pytest simulation/tests/` from repo root died with `ModuleNotFoundError` on `from server.kernel import KernelService`, even tho `python -m pytest` worked fine (cause `-m` adds CWD to `sys.path`). added `pythonpath = .` and `testpaths = simulation/tests` to `pytest.ini` so both work the same.

## 2026-04-08: built the economy around closed-loop money conservation #decision

built the economic kernel as a PettingZoo `ParallelEnv` with one strict rule: `step()` cannot create or destroy money. consumers earn wages and spend on consumption, producers take in revenue and pay wages, so every dollar has a counterparty.

`test_money_conservation` guards that invariant so Gini and Lorenz numbers actually mean something. when taxes came along later, revenue went into an explicit `env.treasury` instead of vanishing.
