# Chia testnet monitor

A live monitor for your farm on Chia's PoS2 testnets: testnet11, and the short-lived test networks
before it. It counts down to the hard fork, shows the chain up to the v1 cut-off by plot version, and
splits your plots, proofs and rewards by v1 and v2. Wins get confetti.

It also checks that plot strength behaves as designed: it recomputes every plot's filter result per
signage point, compares the totals with the harvester's own log, and shows passes, proofs and wins per
strength, as a table or as charts. Running plot jobs, each harvester's lookups, your peers with their
traffic, and a browser tab that changes colour when something is down are on the page too.

![Dashboard](screenshot.png)

## Run it

You need a Chia node running on the testnet. The Chia app from the installer (3.0.0 beta 1 or later) is
enough; you don't need a clone of chia-blockchain. The monitor runs with [uv](https://docs.astral.sh/uv/),
which fetches Python and the Chia code the monitor needs on its first run:

```sh
git clone https://github.com/greimela/chia-testnet-monitor   # or download the zip from GitHub
cd chia-testnet-monitor
uv run server.py --open
```

That opens http://127.0.0.1:8899. Use `--port 9000` if 8899 is taken, and Ctrl-C to stop.

It reads `~/.chia/mainnet`, where the Chia app keeps its data on testnet11 too. For another folder, set
`CHIA_ROOT` or pass `--root`.

To install uv on macOS or Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`. On Windows:
`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`.

Without uv, use any Python from 3.11 to 3.14:

```sh
python3 -m venv .venv
.venv/bin/pip install chia-blockchain==3.0.0b1      # on Windows: .venv\Scripts\pip
.venv/bin/python server.py --open
```

If you run Chia from source, its own venv works too: activate it and run `python server.py`.

## On Windows

Use the steps under [Run it](#run-it) in PowerShell: install uv with the Windows command there, then
`uv run server.py --open`. The Chia app keeps its data in `~\.chia\mainnet`, which the monitor reads by default.

## What it reads

- The full node, farmer, harvester and wallet RPCs, using the certificates in your `CHIA_ROOT`.
- The Chia daemon's event stream, for every harvester's per-signage-point reports.
- `log/debug.log`, for signage points, proofs, warnings and errors. Set the log level to INFO
  (`chia configure --set-log-level INFO`) or the signage-point chart stays empty.

Only the full node and farmer have to be running; the wallet, harvester and solver show up when they are.

Remote harvesters count too: the plot list comes from the farmer, so plot totals, the v1/v2 split and the
plot strength panel cover every harvester connected to it. The Harvesters panel shows each one's lookup
times and filter passes, from the reports every harvester sends the farmer after each signage point. The
dashboard reads those from the Chia daemon (as the GUI does), subscribed as a monitoring tool: it only
listens, and nothing on the harvesters changes. The daemon runs when Chia is started with `chia start`.
Without it, lookups come from this machine's harvester log only.

## Good to know

- It only reads. It never sends a transaction or changes your config.
- The page is served on 127.0.0.1 only. To open it from other machines on your network, start it with
  `--host 0.0.0.0` and browse to `http://<this machine's IP>:8899`. Anyone on that network can then see
  your farm's status, including your reward address and peers.
- v2 plots don't pass the filter until the hard fork height, so "v2 qualities" stays at 0 until then.
- v2 plots need the solver: run `chia_solver`, then
  `chia rpc farmer connect_to_solver '{"host": "localhost", "port": 8666}'`.
  The dashboard warns you if you have v2 plots and the solver isn't connected.
- The fork height, v1 phase-out and filter settings come from your full node, so they match what it
  runs with, including values built into the Chia app rather than set in `config.yaml`. Until the node
  answers, and for nodes older than 3.0.0, they come from `config.yaml` and the values built into the
  Chia version the monitor uses.
- testnet11's chain is too long to load from genesis, so the monitor loads blocks from 20,000 before
  the fork (or the last 20,000 while the fork is further off). Block counts and wins start there.
- Its only dependency is chia-blockchain, pinned in the header of `server.py`. The page loads the
  Archivo font from Google Fonts and canvas-confetti from jsDelivr.

## Credits

The plot strength check and charts, plotting progress, harvesters panel, peers table and traffic charts,
browser tab status and the Windows script (`pos2.ps1`) are by Brandt.

## License

Apache 2.0, like chia-blockchain. See [LICENSE](LICENSE).
