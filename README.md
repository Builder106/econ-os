<picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.png">
    <img src="docs/banner.png" alt="EconOS: Economic Operating System" width="100%">
  </picture>

# EconOS

[![CI (pytest + Playwright)](https://github.com/Builder106/econ-os/actions/workflows/ci.yml/badge.svg)](https://github.com/Builder106/econ-os/actions/workflows/ci.yml)

EconOS simulates an economy of households and firms. Watch prices, output and wealth change in the [live desktop](https://econ-os.vercel.app). Administrators can change taxes or introduce a shock while everyone is watching.

![The EconOS desktop with a Lorenz curve, policy controls and the events log](docs/screenshot.png)

## One simulation, many viewers

The shell accepts read-only commands such as `gini` and `inspect`. An administrator can run `sudo` to unlock policy commands for that connection. The shell receives its own command acknowledgment, and the kernel broadcasts ticks and policy events to all connected desktops.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/user-flow-dark.png">
  <img src="assets/diagrams/user-flow.png" alt="An administrator sends a tax command and gets an acknowledgment on the same connection. The shared kernel sends ticks and events to the administrator and other viewers." width="751">
</picture>

[Diagram source](assets/diagrams/user-flow.html)

<details>
<summary>Watch a tax change reach another viewer</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/admin-tax-dark.gif">
  <img src="docs/media/admin-tax-light.gif" alt="An administrator changes the tax rate in one shell. A second viewer sees the new rate and a policy event.">
</picture>

</details>

## Run locally

From the repository root, with Python 3.11 or newer, uv and Node.js installed:

```bash
uv sync --group dev
npm ci
npm run build
uv run python -m uvicorn server.main:app --port 8000
```

Open http://127.0.0.1:8000. For desktop development, run `npm run dev` with the kernel still on port 8000.

At startup the kernel tries to load saved PPO policies for consumers and producers. Agents sample actions when their policy is unavailable. To train the policies, run `uv run python -m simulation.train`, then restart the kernel.

## Code and deployment

- [Simulation](simulation/) implements the market, including household utility and firm production.
- [Kernel and server](server/) advance the simulation and send state over WebSocket.
- [Desktop](desktop/) displays the market, agent balances and inequality measures. See the [design notes](DESIGN.md) and [asset sources](desktop/design/README.md).

[CI](.github/workflows/ci.yml) gates automatic desktop deployment to Vercel. The shared kernel is updated separately using [Docker Compose](deploy/docker-compose.yml).

[Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)
