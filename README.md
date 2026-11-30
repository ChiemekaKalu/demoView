# demoView

Upload a Counter-Strike 2 demo file and get back a scoreboard and a scrubbable 2D replay of every round, behind a shareable link.

The demo parser is written from scratch in Go: no parsing library, just the binary format, a bit reader and Valve's protobuf definitions. Everything around it is a serverless pipeline on Cloudflare that parses in the cloud, recovers from its own failures and reparses every match when the parser improves.

**[See the findings: what decides a CS2 round, from pro demos](https://demoview-api-dev.chiemeka-kalu.workers.dev/findings)** · [try a sample replay](https://demoview-api-dev.chiemeka-kalu.workers.dev/m/sample) (no upload needed)

![2D replay of a round on Mirage: player positions and view directions, grenades, a kill feed and a scrubber with kill marks](docs/replay.png)

## What it does

- **Scoreboard:** kills, deaths, assists, ADR and headshot percentage per player, plus every round's winner and how it was won.
- **2D replay:** every round at 64 Hz on the map's radar, with player positions and view direction, deaths, grenade paths and effects, a synced kill feed, speed control and `?t=42` links to a moment.
- **Share links:** each match gets an unlisted URL. Nothing runs on your machine after the upload.
- **Match Pulse:** a win-probability line under the scrubber with kill marks sized by how much they swung the round (behind a flag).

## How it works

```mermaid
flowchart LR
    U[Browser] -- presigned PUT --> R2[(R2)]
    U -- confirm --> W[Worker API]
    W -- enqueue --> Q[[Queue]]
    Q --> C[Consumer]
    C -- POST /parse --> P[Parser container]
    P -- stream demo --> R2
    P -- match.json + rounds --> R2
    C -- summary rows --> D[(D1)]
    U -- poll + fetch --> W
    W --> D
    W --> R2
```

1. The browser uploads the demo straight to R2 through a presigned URL. Demos run to hundreds of MB, and a Worker is capped at 128 MB.
2. The Worker hashes the object, reuses the existing match if the same demo was uploaded before, and otherwise enqueues a parse.
3. A queue consumer calls the Go parser, which runs in a Cloudflare Container. It streams the demo from R2 and writes `match.json` plus one replay file per round.
4. The consumer writes the summary to D1, and the viewer fetches finished files. All analysis happens at parse time, so the viewer only draws.

## The parser

A CS2 demo is a stream of Snappy-compressed protobuf frames wrapping a bit-packed stream of network messages. Player positions are not stored as events. They have to be rebuilt by replaying the game's entity updates, which are delta-encoded against baselines and addressed with Huffman-coded field paths.

The parser handles all of it as a stream, without loading the demo into memory:

| Stage | What it does |
| ----- | ------------ |
| Frames | File header, command stream, Snappy and protobuf decoding |
| Net messages | A bit-level reader for the packet bitstream |
| Game events | Decoded against the demo's own descriptor list, since event ids shift between patches |
| Identity | Player slots mapped to names, Steam ids and teams through string tables |
| Match logic | Rounds, sides, halves, overtime and winners inferred from events, because newer demos no longer record round results directly |
| Entities | Serializers, string-table baselines, field paths and per-type decoders |
| Extraction | Per-tick player and grenade tracks, written as one columnar file per round |

## How I know it's right

Parsing a binary format from scratch is easy to get almost right, so every change is checked against an answer key. An open-source parser (demoinfocs-golang) runs as a test oracle in a separate Go module that the parser cannot import, and a diff tool compares the two outputs field by field.

| Check | Result |
| ----- | ------ |
| Scoreboard against the game's own counters | Exact K/D/A, headshots and ADR for 80 of 80 players across 8 matches |
| Positions against the oracle | Agreement on 100% of frames across 10 demos (x and y within 1 unit, yaw within 1°) |
| 132 public pro tournament demos | 0 blocking differences in rounds, winners, sides or kills |
| Performance, one core | A 336 MiB demo parses with replay files in 3.4 s at a 108 MiB peak |
| Truncated input | 2,000 truncations of the fixtures all fail cleanly, with no panic |
| Fuzzing | Targets for the bit reader, frame loop, field paths, string tables and entity updates |
| Determinism | Two parses in separate processes are byte-identical |

## The pipeline

- **Zero-downtime reparse.** Each parse writes under its own prefix with a manifest last, and D1 swaps a pointer with a conditional update. An hourly cron moves every match to the newest parser build. A poller made 9,228 requests during a full reparse and saw no 404 and no mix of versions.
- **Self-recovery.** Retries, a dead-letter queue and a sweeper for stuck matches. In a fault-injection drill, 20 of 20 uploads ended with a coded error and none hung.
- **Graceful degradation.** If entity decoding meets data it can't read, the scoreboard still ships and the replay files fall back to the oracle.
- **CI/CD.** GitHub Actions runs every check, then deploys dev, then prod. Nothing ships unless the checks pass.

## Stack

| Part | Built with |
| ---- | ---------- |
| Parser | Go, protobuf, Snappy |
| API and pipeline | Cloudflare Workers (TypeScript), R2, D1, Queues, Containers, Durable Objects, cron triggers |
| Viewer | Preact, TypeScript, Vite, Canvas 2D |
| Contract | JSON Schema, with a validator and synthetic samples |
| CI/CD | GitHub Actions, Docker |

## Layout

| Path | What |
| ---- | ---- |
| `parser/` | The demo parser: the `demo` CLI and the parse service that runs in the container |
| `worker/` | The Worker: API routes, queue consumers, crons and D1 migrations. Routes and response shapes are in [`worker/README.md`](worker/README.md) |
| `web/` | The viewer |
| `schema/` | The contract: JSON Schemas for `match.json`, round files and `pulse.json`, a validator, and samples to build against |
| `tools/` | `oracle/` is the reference exporter. `align/` checks radar alignment, `adr/` holds research scripts, and `local/` stops local dev servers |
| `.github/` | CI and deploys. Secrets and setup are in [`.github/README.md`](.github/README.md) |

## Run it locally

Requires Go 1.25+ and Node 22+.

```sh
cd web && npm install && VITE_FIXTURES=1 npm run dev    # the whole app on sample data, no backend

cd parser && go test ./...
cd parser && go run ./cmd/demo parse path/to/match.dem --out out/

cd worker && npm install && npm test
cd worker && npm run dev                 # wrangler dev, D1 and Queues emulated locally

cd schema && npm install && npm test
```

Demos are never committed. Local copies go in `parser/testdata/demos/`, which is gitignored.

## Docs

- [`.claude/wiki/`](.claude/wiki/README.md) is a tour of how it all fits together, with diagrams: the [demo format](.claude/wiki/demo-format.md), the [parser](.claude/wiki/parser.md), [match logic](.claude/wiki/match-logic.md) and [testing](.claude/wiki/testing.md).
- [`.claude/spec.md`](.claude/spec.md) is the product spec, and [`.claude/plan.md`](.claude/plan.md) tracks its checkpoints.

The only game input is a `.dem` file. Nothing here reads or touches a running game.
