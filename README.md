<p align="center">
  <img src="docs/assets/logo.png" alt="Sawgrass" width="420">
</p>

<h3 align="center">An open-source multiplayer roleplay server, built for 4096 players in one world</h3>

<p align="center">
  <a href="https://github.com/sawgrass-mp/sawgrass/actions/workflows/ci.yml"><img src="https://github.com/sawgrass-mp/sawgrass/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <img src="https://img.shields.io/badge/rust-2024_edition-14e1f0" alt="Rust 2024 edition">
  <img src="https://img.shields.io/badge/target-4096_players-7cf000" alt="Target: 4096 players">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-AGPL--3.0-14e1f0" alt="Licence: AGPL-3.0"></a>
  <img src="https://img.shields.io/badge/built_by-people_%2B_AI_agents-7cf000" alt="Built by people and AI agents">
</p>

<p align="center">
  <a href="https://t.me/sawgrass_mp"><img src="https://img.shields.io/badge/Telegram-@sawgrass__mp-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram: @sawgrass_mp"></a>
  <a href="https://x.com/sawgrass_mp"><img src="https://img.shields.io/badge/X-@sawgrass__mp-000000?style=for-the-badge&logo=x&logoColor=white" alt="X: @sawgrass_mp"></a>
</p>

<p align="center">
  <a href="#roadmap">Roadmap</a> ·
  <a href="#where-the-project-is">Status</a> ·
  <a href="#how-it-fits-together">Architecture</a> ·
  <a href="#measured-choices">Measured choices</a> ·
  <a href="#how-it-is-built">How it is built</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#community">Community</a>
</p>

---

Sawgrass is a multiplayer roleplay platform for Grand Theft Auto VI, written in Rust: a dedicated server that holds
**4096 players in one world**, with roleplay game modes written as sandboxed scripts.

## Where the project is

> [!IMPORTANT]
> **There is no public playable build yet.** The game does not run on PC by itself. Players will run it through
> [VIctory](https://github.com/Marvisak/VIctory) or [XCL](https://github.com/ivall/xcl), which run the Xbox Series
> build natively on Windows. With a local VIctory build, two real players already meet on one Sawgrass server and
> see each other: each remote player is a clone of the local player's ped that walks and stands like the game's
> own. **Two players already ride in one car**: one drives, the other sits beside them, and the car moves the same
> way for both through the server. Cars far away, more passengers and car damage come next.

| | Done | Now | Next |
|:-:|---|---|---|
| **Server** | Parallel tick for 4096 players, delta snapshots, movement and rate checks, RocksDB single writer, Luau resources | Voice relay | Accounts, characters, economy and the rest of the roleplay base |
| **Client** | Module loaded by VIctory, joins a server from inside the game, remote players shown and moving, two players in one car | Smooth remote cars, cars far away, several passengers, car damage | Shootouts, voice, animations and clothing |

## Roadmap

```mermaid
flowchart LR
    A["✅ Foundation<br>and measurements"] --> B["✅ Server<br>without the game"]
    B --> C["🛠️ Players<br>in the game"]
    C --> D["🛠️ Cars"]
    D --> E["🎯 Shootouts,<br>voice, looks"]
    E --> F["🎯 Roleplay<br>base"]
    F --> G["⚪ Launcher<br>and releases"]
    G --> H["⚪ Scale"]

    classDef done fill:#0f3d2e,stroke:#7cf000,color:#e8ffe0
    classDef now fill:#3d330f,stroke:#f0c000,color:#fff6d6
    classDef next fill:#0f2f3d,stroke:#14e1f0,color:#e0fbff
    classDef later fill:#1e1e1e,stroke:#666,color:#bbb
    class A,B done
    class C,D now
    class E,F next
    class G,H later
```

<sub>✅ done · 🛠️ in progress · 🎯 next, open to claim · ⚪ later. Every task below links to its issue; tasks marked
`race` can be claimed by several contributors at once, and the first pull request that lands wins.</sub>

### ✅ Milestone 1: the server, without the game

Built and load-tested with headless bots that speak the real protocol, long before the game ran on PC.

- A world server with a parallel tick, dense entity slots and a dense visibility grid: **3,800 bots** fit on two
  cores at 20 Hz, and 30 Hz is the default.
- Delta snapshots cut to the nearest entities, QUIC through quinn, movement validation, per-connection limits and an
  overload policy tested with bots that misbehave on purpose.
- Peds, vehicles, NPCs and objects as server entities with owners, seats, and hits checked against the snapshot
  history.
- Roleplay state in memory behind one RocksDB writer, wallets in the server, Luau resources with deadlines and memory
  caps.
- Every one of these choices was measured first: [measured choices](#measured-choices).

### 🛠️ Milestone 2: players in the game

The client module runs inside the game under VIctory, on one of the game's script threads, and talks to the server.

| | Task | |
|:-:|---|---|
| ✅ | Module loaded through VIctory's mod loader, calls the game through script natives | [CLIENT-18](https://github.com/sawgrass-mp/sawgrass/issues/256) · [CLIENT-25](https://github.com/sawgrass-mp/sawgrass/issues/280) |
| ✅ | Joins a server from inside the game and sends the local player's position | [CLIENT-26](https://github.com/sawgrass-mp/sawgrass/issues/282) · [CLIENT-28](https://github.com/sawgrass-mp/sawgrass/issues/286) |
| ✅ | **Remote players as clones of the local player's ped**, walking with the game's own tasks (local builds) | [CLIENT-34](https://github.com/sawgrass-mp/sawgrass/issues/300) · PR [#311](https://github.com/sawgrass-mp/sawgrass/pull/311) |
| 🛠️ | Remote peds jump and climb like the game's own | PR [#314](https://github.com/sawgrass-mp/sawgrass/pull/314) |
| 🔍 | Spawned entities always visible | [CLIENT-29](https://github.com/sawgrass-mp/sawgrass/issues/290) · PR [#315](https://github.com/sawgrass-mp/sawgrass/pull/315) |
| 🛠️ | Always day: a noon clock on the server, set in the game | [CLIENT-38](https://github.com/sawgrass-mp/sawgrass/issues/320) · PR [#319](https://github.com/sawgrass-mp/sawgrass/pull/319) |

### 🛠️ Milestone 3: cars

Two players already ride in one car in the game: the passenger gets in beside the driver, the driver's client
simulates the car, and the server carries it to the other player. What is left is cars far from the player, cars
with more players in them, and the car's state: tyres, doors, lights, engine and damage.

| | Task | |
|:-:|---|---|
| ✅ | Seats asked of the server, server cars that follow their driver with the game's physics (local builds) | PR [#310](https://github.com/sawgrass-mp/sawgrass/pull/310) |
| ✅ | **Two players in one car**: a passenger seat beside another player, the car synced through the server | [CLIENT-37](https://github.com/sawgrass-mp/sawgrass/issues/317) · PR [#318](https://github.com/sawgrass-mp/sawgrass/pull/318) |
| 🛠️ | **Remote cars that look smooth**: a frame-rate independent follow, route recording, a bot that drives a route | [CLIENT-36](https://github.com/sawgrass-mp/sawgrass/issues/313) · PRs [#321](https://github.com/sawgrass-mp/sawgrass/pull/321), [#322](https://github.com/sawgrass-mp/sawgrass/pull/322) |
| 🎯 | **Cars far away**: a remote car leaves and comes back into the game's streaming range with its occupants, no ghosts | [CLIENT-44](https://github.com/sawgrass-mp/sawgrass/issues/341) · L |
| 🎯 | **Several players in one car**: every seat synced, the driver getting out, a passenger taking the wheel | [CLIENT-45](https://github.com/sawgrass-mp/sawgrass/issues/342) · L |
| 🎯 | **Car state**: burst tyres, doors, lights, siren, engine and damage seen by every player | [CLIENT-46](https://github.com/sawgrass-mp/sawgrass/issues/343) · L |

### 🎯 Milestone 4: shootouts, voice and looks

Open to claim now.

| | Task | Size |
|:-:|---|:-:|
| 🎯 | [CLIENT-39](https://github.com/sawgrass-mp/sawgrass/issues/323) **Shootouts, part 1**: shots and hits from the game reach the server | L |
| 🎯 | [CLIENT-40](https://github.com/sawgrass-mp/sawgrass/issues/324) **Shootouts, part 2**: health from the server, death and respawn | M |
| 🎯 | [NET-13](https://github.com/sawgrass-mp/sawgrass/issues/325) **Voice relay** on the server: Opus frames to players nearby | M |
| 🎯 | [CLIENT-41](https://github.com/sawgrass-mp/sawgrass/issues/326) **Voice chat in the game**: push-to-talk and playback by distance | M |
| 🎯 | [CLIENT-42](https://github.com/sawgrass-mp/sawgrass/issues/327) **Animations and clothing** of remote players | M |

### 🎯 Milestone 5: the roleplay base

Open to claim now. Built over the public scripting API and the single writer, and tested in the game.

| | Task | Size |
|:-:|---|:-:|
| 🎯 | [RP-1](https://github.com/sawgrass-mp/sawgrass/issues/328) **Accounts and characters**: login, create and choose a character, save it | L |
| 🎯 | [RP-2](https://github.com/sawgrass-mp/sawgrass/issues/329) **Text chat** with `/me`, `/do`, `/ooc` and a hearing radius | M |
| 🎯 | [RP-3](https://github.com/sawgrass-mp/sawgrass/issues/330) **Inventory** on the server | M |
| 🎯 | [RP-4](https://github.com/sawgrass-mp/sawgrass/issues/331) **Economy**: shops and transfers between players | M |
| 🎯 | [RP-5](https://github.com/sawgrass-mp/sawgrass/issues/332) **Factions**: police and medics with ranks and permissions | L |
| 🎯 | [RP-6](https://github.com/sawgrass-mp/sawgrass/issues/333) **Admin tools**: kick, ban, teleport, spectate and an action log | M |
| 🎯 | [RP-7](https://github.com/sawgrass-mp/sawgrass/issues/334) **Vehicle ownership**: keys, garage and fuel | L |
| 🎯 | [SRV-26](https://github.com/sawgrass-mp/sawgrass/issues/335) **The server trusts no client**: money, inventory and damage checks with cheating bots | M |
| ⚪ | DB-6 and DB-7: the write-ahead log copied to a second machine, and the PostgreSQL archive | |

### ⚪ Later

- **Launcher and releases**: detects the player's runtime and checks its build, installs the signed client module,
  auto-update, a server list.
- **Scale**: real players on public servers, gateways in their own processes, zones only if measurements call for
  them, operations and moderation.

Each step's work, dependencies and risks are in [docs/roadmap.md](docs/roadmap.md).

<details>
<summary><b>Progress by roadmap step, and every task</b> (generated)</summary>

<!-- progress:start (generated by scripts/progress.py; do not edit by hand) -->

<p align="center"><img src="docs/assets/progress.svg" alt="Progress: step 7 of 11, Client module in the game, started, 28 of 34 done" width="100%"></p>

**📍 We are here: step 7 of 11, client module in the game** (roadmap stage 3, client in the game): started, 28 of 34 done. A step is done when its last task is merged, so the marker follows `main`, not the plans; a step that has started in the game holds the marker while earlier steps finish their open tasks alongside it. Difficulty is the maintainers' estimate of risk and unknowns, not of size: the hardest part starts with the client in the game. Each step's work, dependencies and risks are in [docs/roadmap.md](docs/roadmap.md#steps-in-detail).

| | Step | What it covers | Gate | Difficulty | Tasks |
|---|---|---|---|---|---|
| ✅ | [**1. Foundation**](docs/roadmap.md#1-foundation)<br><sub>Stage 0</sub> | Workspace, rules, CI, claim bot, review agent | — | 🟢 **Easy**<br><sub>Known tools, no game and no server code</sub> | done |
| ✅ | [**2. Prototype and measurements**](docs/roadmap.md#2-prototype-and-measurements)<br><sub>Stage 1</sub> | First server, protocol and load-test bots; the storage, transport, serialization, compression, visibility, scripting, voice, tick and allocator comparisons, checked on the real server | — | 🟡 **Medium**<br><sub>A first server and many benchmarks, but each one small and without the game</sub> | 46 of 46 done |
| ✅ | [**3. Make the tick fit**](docs/roadmap.md#3-make-the-tick-fit)<br><sub>Stage 1, plan phase 1</sub> | jemalloc, one hand-off of datagrams per tick, dense entity slots, dense grid with bitset visible sets, per-player work in parallel | 3,000 bots in the 1.5 km square on one machine, no dropped bots, tick p99 under 35 ms (70% of the 20 Hz interval) | 🟠 **Hard**<br><sub>Rebuilds the core of the tick: entity slots, the visibility index and parallel work that must stay deterministic</sub> | 5 of 5 done: ✅ [SRV-6](https://github.com/sawgrass-mp/sawgrass/issues/94) · ✅ [NET-9](https://github.com/sawgrass-mp/sawgrass/issues/95) · ✅ [IM-4](https://github.com/sawgrass-mp/sawgrass/issues/96) · ✅ [IM-5](https://github.com/sawgrass-mp/sawgrass/issues/97) · ✅ [SRV-7](https://github.com/sawgrass-mp/sawgrass/issues/98) |
| ✅ | [**4. Fewer bytes, then 30 Hz**](docs/roadmap.md#4-fewer-bytes-then-30-hz)<br><sub>Stage 1, plan phase 2</sub> | Delta snapshots, visible sets cut to a byte budget, 30 Hz by default | 4,096 bots from a second machine: the roadmap's stage 1 gate | 🟡 **Medium**<br><sub>The formats are chosen and measured; delta snapshots against acknowledgements need care, the rest is plumbing</sub> | 3 of 3 done: ✅ [NET-11](https://github.com/sawgrass-mp/sawgrass/issues/107) · ✅ [IM-6](https://github.com/sawgrass-mp/sawgrass/issues/112) · ✅ [SRV-8](https://github.com/sawgrass-mp/sawgrass/issues/224) |
| ✅ | [**5. Reliability of the realtime core**](docs/roadmap.md#5-reliability-of-the-realtime-core)<br><sub>Stage 1, plan phase 3</sub> | Movement validation, per-connection limits, overload policy, misbehaving bots as a load test | — | 🟡 **Medium**<br><sub>Well-known techniques; the work is covering every abuse case and testing it with hostile bots</sub> | 4 of 4 done: ✅ [SRV-9](https://github.com/sawgrass-mp/sawgrass/issues/117) · ✅ [NET-12](https://github.com/sawgrass-mp/sawgrass/issues/119) · ✅ [SRV-10](https://github.com/sawgrass-mp/sawgrass/issues/121) · ✅ [BOT-4](https://github.com/sawgrass-mp/sawgrass/issues/124) |
| 🛠️ | [**6. Roleplay foundations**](docs/roadmap.md#6-roleplay-foundations)<br><sub>Stage 2, plan phase 4</sub> | One writer with RocksDB, WAL copy to a second machine, PostgreSQL archive, Luau runtime with deadlines and memory caps, wallets in the server, voice relay; no roleplay gameplay yet | — | 🟠 **Hard**<br><sub>Money must never be lost: a durable single writer with a replicated log, plus a sandboxed script runtime</sub> | 3 of 6 done: ✅ [DB-5](https://github.com/sawgrass-mp/sawgrass/issues/126) · ✅ [DB-8](https://github.com/sawgrass-mp/sawgrass/issues/161) · ⚪ DB-6 · ⚪ DB-7 · ✅ [SCRIPT-3](https://github.com/sawgrass-mp/sawgrass/issues/130) · ⚪ NET-13 |
| 📍 | [**7. Client module in the game**](docs/roadmap.md#7-client-module-in-the-game)<br><sub>Stage 3</sub> | VIctory adapter with module loading through an API proposed upstream; game functions found per build; hooks for the frame, peds, vehicles, input, camera and streaming; single-player systems turned off; the real GameApi; XCL's adapter later | Starts when the game runs on PC through VIctory or XCL with a controllable character; done when two clients on one server see each other move | 🔴 **Very hard**<br><sub>The hardest part: an undocumented game on a young runtime, functions found by pattern per runtime and game version, everything can change with a game or runtime update</sub> | started, 28 of 34 done |
| ⏸️ | [**8. Roleplay base**](docs/roadmap.md#8-roleplay-base)<br><sub>Stage 3</sub> | Characters, money, inventory, property, jobs and admin tools as resources over the public scripting API | Starts once two clients see each other in one world (step 7's gate) | 🟡 **Medium**<br><sub>Resources over a finished scripting API and ledger; the risk is an API that is hard to change once resources depend on it</sub> | waiting for the game |
| ⏸️ | [**9. Sync in the game**](docs/roadmap.md#9-sync-in-the-game)<br><sub>Stage 3, plan phase 5</sub> | Interpolation and prediction of players, animations and ped tasks, vehicles with owners, weapons and damage decided by the server, world state, NPCs, in-game UI, client scripts, voice; the server side and the code over the fake GameApi can start before the game | Players see each other move, drive and fight in one world | 🔴 **Very hard**<br><sub>Game physics and animation the server does not own; animations and ped tasks are the largest piece of work</sub> | server side ready, waiting for the game |
| ⚪ | [**10. Launcher and releases**](docs/roadmap.md#10-launcher-and-releases)<br><sub>Stage 4</sub> | Detects the runtime and checks its build, installs the signed client module, auto-update, server list, downloads server resources, release process | — | 🟡 **Medium**<br><sub>Known technology (Tauri, signing, updates), but a security boundary on every player's machine</sub> | not started |
| ⚪ | [**11. Scale**](docs/roadmap.md#11-scale)<br><sub>Stage 5</sub> | Real players on public servers, gateways in their own processes if the gateway limits, zones with entity hand-off only if measurements call for them, operations and moderation | — | 🔴 **Very hard**<br><sub>Real players behave unlike bots; zones with hand-off are the most error-prone step of the architecture</sub> | not started |

Tooling and docs run alongside every step: 29 of 37 tasks done.

Outside the plan, not counted in any step until a phase of [docs/implementation-plan.md](docs/implementation-plan.md) lists them: 🟢 [SRV-12](https://github.com/sawgrass-mp/sawgrass/issues/122) · 🔍 [BOT-12](https://github.com/sawgrass-mp/sawgrass/issues/302) · 🛠️ [SCRIPT-5](https://github.com/sawgrass-mp/sawgrass/issues/157).

<details>
<summary><b>All tasks</b>: 131 done, 3 in review, 5 in progress, 6 ready, 6 planned</summary>

| | Task | Step | Size | Status |
|---|---|---|---|---|
| ✅ | [NET-1](https://github.com/sawgrass-mp/sawgrass/issues/2): Packet format and quantization | 2. Prototype | S | done |
| ✅ | [NET-2](https://github.com/sawgrass-mp/sawgrass/issues/3): Client\-to\-gateway connection over QUIC | 2. Prototype | M | done |
| ✅ | [NET-3](https://github.com/sawgrass-mp/sawgrass/issues/59): Compare network transports for the client connection | 2. Prototype | M | done |
| ✅ | [NET-4](https://github.com/sawgrass-mp/sawgrass/issues/60): Compare packet serialization formats on game messages | 2. Prototype | M | done |
| ✅ | [NET-5](https://github.com/sawgrass-mp/sawgrass/issues/63): Compare packet compression on game messages | 2. Prototype | M | done |
| ✅ | [NET-6](https://github.com/sawgrass-mp/sawgrass/issues/71): Game payloads for client state, snapshots and events | 2. Prototype | M | done |
| ✅ | [NET-7](https://github.com/sawgrass-mp/sawgrass/issues/68): Compare proximity voice chat options for 4096 players | 2. Prototype | M | done |
| ✅ | [NET-8](https://github.com/sawgrass-mp/sawgrass/issues/89): Record snapshots from the bots and check serialization and compression on them | 2. Prototype | M | done |
| ✅ | [NET-14](https://github.com/sawgrass-mp/sawgrass/issues/108): Server and bots speak delta snapshots | 2. Prototype | M | done |
| ✅ | [NET-18](https://github.com/sawgrass-mp/sawgrass/issues/176): Tell a client where the server holds an entity after a refused state | 2. Prototype | M | done |
| ✅ | [NET-19](https://github.com/sawgrass-mp/sawgrass/issues/203): New events without touching every reader | 2. Prototype | M | done |
| ✅ | [NET-20](https://github.com/sawgrass-mp/sawgrass/issues/205): Shot reports on the wire, with their own rate limit | 2. Prototype | M | done |
| ✅ | [NET-22](https://github.com/sawgrass-mp/sawgrass/issues/243): Check hits at the client's render time, between two snapshot ticks | 2. Prototype | M | done |
| ✅ | [SRV-1](https://github.com/sawgrass-mp/sawgrass/issues/5): Tick loop with metrics | 2. Prototype | M | done |
| ✅ | [SRV-2](https://github.com/sawgrass-mp/sawgrass/issues/20): follow\-ups\: bounded metrics window, robust rate tests, measured between\-hook time | 2. Prototype | M | done |
| ✅ | [SRV-3](https://github.com/sawgrass-mp/sawgrass/issues/72): Players join the world through an in\-process gateway | 2. Prototype | M | done |
| ✅ | [SRV-4](https://github.com/sawgrass-mp/sawgrass/issues/69): Compare tick models for 4096 players | 2. Prototype | M | done |
| ✅ | [SRV-5](https://github.com/sawgrass-mp/sawgrass/issues/70): Compare memory allocators and async runtimes on the gateway, tick and storage paths | 2. Prototype | M | done |
| ✅ | [SRV-11](https://github.com/sawgrass-mp/sawgrass/issues/115): Gateway and tick threads share the cores without overlap | 2. Prototype | M | done |
| ✅ | [SRV-20](https://github.com/sawgrass-mp/sawgrass/issues/191): Map bounds and movement limits as server settings, with a report\-only mode | 2. Prototype | M | done |
| ✅ | [SRV-21](https://github.com/sawgrass-mp/sawgrass/issues/193): One keep\-radius metric for owned states, and the damage cap doc | 2. Prototype | M | done |
| ✅ | [SRV-22](https://github.com/sawgrass-mp/sawgrass/issues/195): Record what each client sends, and replay it through the bots | 2. Prototype | M | done |
| ✅ | [SRV-23](https://github.com/sawgrass-mp/sawgrass/issues/217): Who is connected, where, and what was refused | 2. Prototype | M | done |
| ✅ | [SRV-24](https://github.com/sawgrass-mp/sawgrass/issues/208): Report\-only also for owned and spawned states | 2. Prototype | M | done |
| ✅ | [SRV-25](https://github.com/sawgrass-mp/sawgrass/issues/242): Stamp the environment with the tick its whole minute began | 2. Prototype | M | done |
| ✅ | [IM-1](https://github.com/sawgrass-mp/sawgrass/issues/4): Spatial grid and visible sets | 2. Prototype | M | done |
| ✅ | [IM-2](https://github.com/sawgrass-mp/sawgrass/issues/77): Compare spatial indexes for visible sets in crowds | 2. Prototype | M | done |
| ✅ | [IM-3](https://github.com/sawgrass-mp/sawgrass/issues/88): Check the visibility index choice with the load\-test bots' movement | 2. Prototype | M | done |
| ✅ | [IM-7](https://github.com/sawgrass-mp/sawgrass/issues/183): Players and moving entities first in the 128\-nearest cut | 2. Prototype | M | done |
| ✅ | [BOT-1](https://github.com/sawgrass-mp/sawgrass/issues/6): Headless bot client | 2. Prototype | M | done |
| ✅ | [BOT-2](https://github.com/sawgrass-mp/sawgrass/issues/7): Load report for N bots | 2. Prototype | S | done |
| ✅ | [BOT-3](https://github.com/sawgrass-mp/sawgrass/issues/87): Measure the real server under the load\-test bots and check the transport and allocator choices | 2. Prototype | M | done |
| ✅ | [BOT-6](https://github.com/sawgrass-mp/sawgrass/issues/140): Honest mass entry and a lighter bot generator | 2. Prototype | M | done |
| ✅ | [BOT-7](https://github.com/sawgrass-mp/sawgrass/issues/178): Bots that pay each other through the ledger | 2. Prototype | M | done |
| ✅ | [BOT-8](https://github.com/sawgrass-mp/sawgrass/issues/196): Play a recorded session through the bots | 2. Prototype | M | done |
| ✅ | [BOT-10](https://github.com/sawgrass-mp/sawgrass/issues/244): Shooters that aim where a client draws the targets | 2. Prototype | M | done |
| ✅ | [BOT-11](https://github.com/sawgrass-mp/sawgrass/issues/260): Fix the four BOT\-5 bot problems from \#231 | 2. Prototype | M | done |
| ✅ | [DB-1](https://github.com/sawgrass-mp/sawgrass/issues/8): Character and wallet schema | 2. Prototype | S | done |
| ✅ | [DB-2](https://github.com/sawgrass-mp/sawgrass/issues/38): Compare SpacetimeDB with PostgreSQL for roleplay state | 2. Prototype | M | done |
| ✅ | [DB-3](https://github.com/sawgrass-mp/sawgrass/issues/45): ADR for roleplay state in server memory with its own write\-ahead log | 2. Prototype | S | done |
| ✅ | [DB-4](https://github.com/sawgrass-mp/sawgrass/issues/47): Add SQLite, redb, RocksDB, LMDB and TigerBeetle to the storage comparison | 2. Prototype | M | done |
| ✅ | [DB-9](https://github.com/sawgrass-mp/sawgrass/issues/220): Answer a retried payment key even after the payee has left | 2. Prototype | M | done |
| ✅ | [DB-10](https://github.com/sawgrass-mp/sawgrass/issues/221): Say that ledger wallets last one connection, and fund them after the slot | 2. Prototype | M | done |
| ✅ | [SCRIPT-1](https://github.com/sawgrass-mp/sawgrass/issues/67): Compare scripting engines for roleplay logic | 2. Prototype | M | done |
| ✅ | [SCRIPT-2](https://github.com/sawgrass-mp/sawgrass/issues/82): Adopt Luau with native code for game\-mode scripts | 2. Prototype | M | done |
| ✅ | [SCRIPT-4](https://github.com/sawgrass-mp/sawgrass/issues/145): Run resources in the server's tick with a script budget | 2. Prototype | M | done |
| ✅ | [SRV-6](https://github.com/sawgrass-mp/sawgrass/issues/94): jemalloc as the global allocator of the server and the bots | 3. Tick fits | M | done |
| ✅ | [NET-9](https://github.com/sawgrass-mp/sawgrass/issues/95): Hand snapshot datagrams to the gateway once per tick from reused buffers | 3. Tick fits | M | done |
| ✅ | [IM-4](https://github.com/sawgrass-mp/sawgrass/issues/96): Dense entity slots with generations and slot\-indexed network state | 3. Tick fits | M | done |
| ✅ | [IM-5](https://github.com/sawgrass-mp/sawgrass/issues/97): Dense grid and bitset visible sets in the server | 3. Tick fits | M | done |
| ✅ | [SRV-7](https://github.com/sawgrass-mp/sawgrass/issues/98): Visible sets and snapshots per player in parallel on rayon | 3. Tick fits | M | done |
| ✅ | [NET-11](https://github.com/sawgrass-mp/sawgrass/issues/107): Delta\-encoded snapshots and fragments in the protocol | 4. 30 Hz | M | done |
| ✅ | [IM-6](https://github.com/sawgrass-mp/sawgrass/issues/112): Cut each snapshot to the nearest visible entities | 4. 30 Hz | M | done |
| ✅ | [SRV-8](https://github.com/sawgrass-mp/sawgrass/issues/224): 30 Hz by default | 4. 30 Hz | M | done |
| ✅ | [SRV-9](https://github.com/sawgrass-mp/sawgrass/issues/117): Validate movement\: map bounds, speed and teleports | 5. Reliability | M | done |
| ✅ | [NET-12](https://github.com/sawgrass-mp/sawgrass/issues/119): Rate limits and caps per connection | 5. Reliability | M | done |
| ✅ | [SRV-10](https://github.com/sawgrass-mp/sawgrass/issues/121): Report overruns by phase and stop cleanly on a panicking system | 5. Reliability | M | done |
| ✅ | [BOT-4](https://github.com/sawgrass-mp/sawgrass/issues/124): Bots that misbehave, as a load\-test scenario | 5. Reliability | M | done |
| ✅ | [DB-5](https://github.com/sawgrass-mp/sawgrass/issues/126): The single writer and its RocksDB store with group commit | 6. Infra | M | done |
| ✅ | [DB-8](https://github.com/sawgrass-mp/sawgrass/issues/161): Players' wallets in the server through the single writer | 6. Infra | M | done |
| ⚪ | DB-6: WAL copy to a second machine before acknowledgement, and the restore procedure (ADR 0003) | 6. Infra | M | planned |
| ⚪ | DB-7: PostgreSQL archive fed from the operation records; `sawgrass-db`'s ledger becomes the archive's schema | 6. Infra | M | planned |
| ✅ | [SCRIPT-3](https://github.com/sawgrass-mp/sawgrass/issues/130): Luau runtime in the server\: resources, events, deadlines and memory caps | 6. Infra | M | done |
| ⚪ | NET-13: Voice relay over the same QUIC connection, Opus frames routed by the visible sets (NET-7) | 6. Infra | M | planned |
| ✅ | [CLIENT-1](https://github.com/sawgrass-mp/sawgrass/issues/134): Client module crate, runtime boundary and per\-build function tables | 7. In game | M | done |
| ✅ | [CLIENT-2](https://github.com/sawgrass-mp/sawgrass/issues/137): GameApi, hooks, asset table and the network core attachment point | 7. In game | M | done |
| ✅ | [CLIENT-3](https://github.com/sawgrass-mp/sawgrass/issues/131): Client network core\: snapshot interpolation and local player correction | 7. In game | M | done |
| ✅ | [CLIENT-4](https://github.com/sawgrass-mp/sawgrass/issues/146): Hook event queue outside the module, the protocol's AssetId, and review follow\-ups from CLIENT\-2 | 7. In game | M | done |
| ✅ | [CLIENT-5](https://github.com/sawgrass-mp/sawgrass/issues/163): Generations on game handles, so late hook events cannot reach a reused handle | 7. In game | M | done |
| ✅ | [CLIENT-6](https://github.com/sawgrass-mp/sawgrass/issues/165): Entity kinds, models and blocks in the network core | 7. In game | M | done |
| ✅ | [CLIENT-7](https://github.com/sawgrass-mp/sawgrass/issues/166): The network core inside the client module | 7. In game | M | done |
| ✅ | [CLIENT-8](https://github.com/sawgrass-mp/sawgrass/issues/172): Measure corners and teleports in the network core's simulation | 7. In game | M | done |
| ✅ | [CLIENT-9](https://github.com/sawgrass-mp/sawgrass/issues/174): Generations for entities older than the module | 7. In game | M | done |
| ✅ | [CLIENT-10](https://github.com/sawgrass-mp/sawgrass/issues/181): Measure corners that fall between snapshots | 7. In game | M | done |
| ✅ | [CLIENT-11](https://github.com/sawgrass-mp/sawgrass/issues/185): Connect the client module to a server, and two clients that see each other | 7. In game | M | done |
| ✅ | [CLIENT-12](https://github.com/sawgrass-mp/sawgrass/issues/189): Send owned entities' states from the network core | 7. In game | M | done |
| ✅ | [CLIENT-13](https://github.com/sawgrass-mp/sawgrass/issues/207): Send owned entity states from the client module | 7. In game | M | done |
| ✅ | [CLIENT-14](https://github.com/sawgrass-mp/sawgrass/issues/235): Apply the server's clock, weather and doors in the client module | 7. In game | M | done |
| ✅ | [CLIENT-15](https://github.com/sawgrass-mp/sawgrass/issues/239): Report the local player's shots and weapon from the client module | 7. In game | M | done |
| ✅ | [CLIENT-16](https://github.com/sawgrass-mp/sawgrass/issues/258): Seat the local player on the server's answer | 7. In game | M | done |
| ✅ | [CLIENT-17](https://github.com/sawgrass-mp/sawgrass/issues/254): Start the client module with the four functions the first milestone needs | 7. In game | M | done |
| ✅ | [CLIENT-18](https://github.com/sawgrass-mp/sawgrass/issues/256): Load the client module through VIctory's mod loader | 7. In game | M | done |
| ✅ | [CLIENT-19](https://github.com/sawgrass-mp/sawgrass/issues/262): Keep one seat request in flight | 7. In game | M | done |
| ✅ | [CLIENT-20](https://github.com/sawgrass-mp/sawgrass/issues/265): Call script natives through VIctory's title\_tls | 7. In game | M | done |
| ✅ | [CLIENT-21](https://github.com/sawgrass-mp/sawgrass/issues/267): Run the module's frame on a script thread | 7. In game | M | done |
| ✅ | [CLIENT-22](https://github.com/sawgrass-mp/sawgrass/issues/269): Start without ped\_spawn and entity\_set\_pose while they are being found | 7. In game | M | done |
| ✅ | [CLIENT-23](https://github.com/sawgrass-mp/sawgrass/issues/272): Send no unapplied corrections and count missing functions apart | 7. In game | M | done |
| ✅ | [CLIENT-24](https://github.com/sawgrass-mp/sawgrass/issues/278): Module README after the first native run in the game | 7. In game | M | done |
| ✅ | [CLIENT-25](https://github.com/sawgrass-mp/sawgrass/issues/280): GameApi over script natives for VIctory | 7. In game | M | done |
| ✅ | [CLIENT-26](https://github.com/sawgrass-mp/sawgrass/issues/282): Connect the module to a server from inside the game | 7. In game | M | done |
| ✅ | [CLIENT-27](https://github.com/sawgrass-mp/sawgrass/issues/284): Keep the frame going when the game refuses a single\-player switch | 7. In game | M | done |
| ✅ | [CLIENT-28](https://github.com/sawgrass-mp/sawgrass/issues/286): Keep an entity handle's full second slot under VIctory | 7. In game | M | done |
| 🟢 | [CLIENT-29](https://github.com/sawgrass-mp/sawgrass/issues/290): Make spawned entities visible, and count the ones that stay hidden | 7. In game | S | ready |
| 🟢 | [CLIENT-30](https://github.com/sawgrass-mp/sawgrass/issues/291): Read the local player's ped block from the game | 7. In game | M | ready |
| 🟢 | [CLIENT-31](https://github.com/sawgrass-mp/sawgrass/issues/292): Apply remote players' ped blocks in the game | 7. In game | M | ready |
| 🟢 | [CLIENT-32](https://github.com/sawgrass-mp/sawgrass/issues/293): Read and apply vehicle blocks in the game | 7. In game | M | ready |
| 🔍 | [CLIENT-33](https://github.com/sawgrass-mp/sawgrass/issues/298): Record the in\-game join with a server in the module README | 7. In game | M | in review |
| 🛠️ | [CLIENT-34](https://github.com/sawgrass-mp/sawgrass/issues/300): Spawn remote players' peds under VIctory through the title's spawn requests | 7. In game | M | in progress |
| ✅ | [NET-15](https://github.com/sawgrass-mp/sawgrass/issues/136): Entity kinds, model ids and the blocks list in delta snapshots | 9. Sync | M | done |
| ✅ | [NET-16](https://github.com/sawgrass-mp/sawgrass/issues/148): The ped block in the protocol | 9. Sync | M | done |
| ✅ | [SRV-18](https://github.com/sawgrass-mp/sawgrass/issues/152): Send entity infos and relay the players' ped blocks | 9. Sync | M | done |
| ✅ | [NET-17](https://github.com/sawgrass-mp/sawgrass/issues/155): The vehicle block and owned\-entity states in the protocol | 9. Sync | M | done |
| ✅ | [SRV-13](https://github.com/sawgrass-mp/sawgrass/issues/158): Vehicles, NPCs and objects as server entities | 9. Sync | M | done |
| ✅ | [SRV-14](https://github.com/sawgrass-mp/sawgrass/issues/168): Owners for vehicles and NPCs, with epochs and the ownership event | 9. Sync | M | done |
| ✅ | [SRV-19](https://github.com/sawgrass-mp/sawgrass/issues/169): Take owned states only from their owner, checked, with the damage rule | 9. Sync | M | done |
| ✅ | [SRV-15](https://github.com/sawgrass-mp/sawgrass/issues/200): Seats, entered and left on request and decided by the server | 9. Sync | M | done |
| ✅ | [NET-21](https://github.com/sawgrass-mp/sawgrass/issues/238): Answer every seat request with granted or the reason it was refused | 9. Sync | M | done |
| ✅ | [SRV-16](https://github.com/sawgrass-mp/sawgrass/issues/213): Hit reports checked against the snapshot history, with damage and death on the server | 9. Sync | M | done |
| ✅ | [SRV-17](https://github.com/sawgrass-mp/sawgrass/issues/215): Clock, weather and doors sent on joining and on change | 9. Sync | M | done |
| ✅ | [BOT-5](https://github.com/sawgrass-mp/sawgrass/issues/219): Bots that drive, change seats and shoot | 9. Sync | M | done |
| ✅ | [BOT-9](https://github.com/sawgrass-mp/sawgrass/issues/232): Bots shoot only intact vehicles, keep driving speed and check their seat | 9. Sync | M | done |
| 🟢 | [SRV-12](https://github.com/sawgrass-mp/sawgrass/issues/122): Show movement refusals per player for admins | Outside the plan | M | ready |
| 🔍 | [BOT-12](https://github.com/sawgrass-mp/sawgrass/issues/302): Let the bots walk around a chosen centre and height | Outside the plan | M | in review |
| 🛠️ | [SCRIPT-5](https://github.com/sawgrass-mp/sawgrass/issues/157): Turn off a resource that keeps overrunning | Outside the plan | M | in progress |
| ⚪ | [OPS-1](https://github.com/sawgrass-mp/sawgrass/issues/9): Benchmark regression gate | Tooling and docs | M | planned |
| ⚪ | [OPS-2](https://github.com/sawgrass-mp/sawgrass/issues/10): Markdown link check | Tooling and docs | S | planned |
| ⚪ | [OPS-3](https://github.com/sawgrass-mp/sawgrass/issues/11): Protocol version gate | Tooling and docs | S | planned |
| ✅ | [OPS-4](https://github.com/sawgrass-mp/sawgrass/issues/12): Review agent, comment\-only mode | Tooling and docs | L | done |
| ✅ | [OPS-5](https://github.com/sawgrass-mp/sawgrass/issues/29): Guard pull requests against smuggled workflows, vandalism and shell injection | Tooling and docs | M | done |
| ✅ | [OPS-6](https://github.com/sawgrass-mp/sawgrass/issues/33): Run the policy checks as a required CI job | Tooling and docs | S | done |
| ✅ | [OPS-7](https://github.com/sawgrass-mp/sawgrass/issues/36): Dispatcher labels approved tasks ready | Tooling and docs | S | done |
| 🛠️ | [OPS-8](https://github.com/sawgrass-mp/sawgrass/issues/43): Relicense the project for any storage and both client runtimes | Tooling and docs | S | in progress |
| ✅ | [OPS-9](https://github.com/sawgrass-mp/sawgrass/issues/49): Automatic ready, claims and model declaration for the maintainer's account | Tooling and docs | S | done |
| ✅ | [OPS-10](https://github.com/sawgrass-mp/sawgrass/issues/51): Let the claims link job label pull requests and survive one failure | Tooling and docs | S | done |
| ✅ | [OPS-11](https://github.com/sawgrass-mp/sawgrass/issues/55): Review agent merges the maintainer's pull requests that pass | Tooling and docs | S | done |
| ✅ | [OPS-12](https://github.com/sawgrass-mp/sawgrass/issues/128): Install libclang for the RocksDB build in CI | Tooling and docs | M | done |
| 🛠️ | [OPS-13](https://github.com/sawgrass-mp/sawgrass/issues/261): Raise the workspace rust\-version to 1\.94 | Tooling and docs | M | in progress |
| 🟢 | [OPS-14](https://github.com/sawgrass-mp/sawgrass/issues/294): Build the client module on Windows in CI | Tooling and docs | S | ready |
| ✅ | [OPS-15](https://github.com/sawgrass-mp/sawgrass/issues/289): Let several contributors race on one task | Tooling and docs | S | done |
| ✅ | [DOC-1](https://github.com/sawgrass-mp/sawgrass/issues/13): Wire format in architecture\.md | Tooling and docs | S | done |
| ✅ | [DOC-2](https://github.com/sawgrass-mp/sawgrass/issues/23): README with project status and generated progress | Tooling and docs | M | done |
| ✅ | [DOC-3](https://github.com/sawgrass-mp/sawgrass/issues/34): Support Leonida and XCL as client runtimes | Tooling and docs | S | done |
| ✅ | [DOC-5](https://github.com/sawgrass-mp/sawgrass/issues/53): Target VIctory as the client runtime | Tooling and docs | M | done |
| ✅ | [DOC-6](https://github.com/sawgrass-mp/sawgrass/issues/57): Transparent background for the README logo | Tooling and docs | M | done |
| ✅ | [DOC-7](https://github.com/sawgrass-mp/sawgrass/issues/85): Official Telegram and X links in the README | Tooling and docs | M | done |
| ✅ | [DOC-8](https://github.com/sawgrass-mp/sawgrass/issues/93): Implementation plan from the measured choices to the server | Tooling and docs | M | done |
| ✅ | [DOC-9](https://github.com/sawgrass-mp/sawgrass/issues/104): One project progress bar with the development steps and where the project is | Tooling and docs | M | done |
| ✅ | [DOC-10](https://github.com/sawgrass-mp/sawgrass/issues/110): Describe every progress step in the roadmap and mark its difficulty | Tooling and docs | M | done |
| ✅ | [DOC-11](https://github.com/sawgrass-mp/sawgrass/issues/132): ADR for syncing peds, vehicles, damage and world state before the game | Tooling and docs | M | done |
| ✅ | [DOC-12](https://github.com/sawgrass-mp/sawgrass/issues/151): Report the load runs on the project's two machines | Tooling and docs | M | done |
| ✅ | [DOC-13](https://github.com/sawgrass-mp/sawgrass/issues/186): README and roadmap after the first two\-client session plan | Tooling and docs | M | done |
| ✅ | [DOC-14](https://github.com/sawgrass-mp/sawgrass/issues/199): A guide to run a server for a playtest | Tooling and docs | M | done |
| ✅ | [DOC-15](https://github.com/sawgrass-mp/sawgrass/issues/211): Redraw the README pictures with every README update | Tooling and docs | M | done |
| ✅ | [DOC-16](https://github.com/sawgrass-mp/sawgrass/issues/222): Record DB\-8's change to the store writer, and ask scopes to list every crate | Tooling and docs | M | done |
| ✅ | [DOC-17](https://github.com/sawgrass-mp/sawgrass/issues/233): Regenerate the README progress and pictures on current main | Tooling and docs | M | done |
| ✅ | [DOC-18](https://github.com/sawgrass-mp/sawgrass/issues/247): Steps that need the game are not done from their tasks alone | Tooling and docs | M | done |
| ✅ | [DOC-19](https://github.com/sawgrass-mp/sawgrass/issues/250): Record NET\-22's render\-time hit check and 500 ms rewind in ADR 0006 | Tooling and docs | M | done |
| ✅ | [DOC-20](https://github.com/sawgrass-mp/sawgrass/issues/274): README status and progress after the client module's first run in the game | Tooling and docs | M | done |
| ✅ | [DOC-21](https://github.com/sawgrass-mp/sawgrass/issues/276): Show the client step as started after the module's first run in the game | Tooling and docs | M | done |
| 🔍 | [DOC-22](https://github.com/sawgrass-mp/sawgrass/issues/296): README status and progress after a second character in the game | Tooling and docs | M | in review |
| 🛠️ | [DOC-23](https://github.com/sawgrass-mp/sawgrass/issues/304): README status and progress after two players met in the game | Tooling and docs | M | in progress |

</details>

<sub>Generated by `scripts/progress.py` from the task issues, [docs/implementation-plan.md](docs/implementation-plan.md) and [docs/roadmap.md](docs/roadmap.md). The reviewer session refreshes it; see [docs/maintainers.md](docs/maintainers.md#readme-progress).</sub>

<!-- progress:end -->

</details>

## How it fits together

```mermaid
flowchart LR
    L["Launcher<br>(not started)"] -->|starts| G["Game on PC (VIctory or XCL)<br>+ Sawgrass client module and network core"]
    G -->|QUIC| GW["Gateway threads<br>(in the server process today)"]
    B["Load-test bots<br>(same protocol, no game;<br>also replay recorded sessions)"] -->|QUIC| GW
    GW -->|states, events| W["World simulation<br>(dense slots, parallel tick,<br>movement checks, interest management)"]
    W --> S["Luau resources<br>(budget per tick)"]
    W --> DB[("RocksDB<br>single writer")]
    DB -.->|archive, planned| PG[(PostgreSQL)]
    W -.->|planned| M[Web map]
```

- **World simulation** (`crates/sawgrass-server`): one multithreaded process that owns authority decisions,
  runs the game-mode scripts within a budget per tick and decides who sees what, per player in parallel.
- **Gateways** (`crates/sawgrass-gateway`) hold player connections over QUIC and scale out.
- **Protocol** (`crates/sawgrass-protocol`): the wire format every peer shares.
- **Roleplay state** (`crates/sawgrass-store`): one writer to RocksDB; PostgreSQL (`crates/sawgrass-db`) becomes
  its archive.
- **Scripts** (`crates/sawgrass-script`, `resources/`): game modes in Luau with deadlines and memory caps.
- **Client module** (`crates/sawgrass-client-module`, `crates/sawgrass-netcode`): loaded into the game under
  VIctory or XCL; its network core interpolates other players and corrects the local one.
- **Load-test bots** (`crates/sawgrass-bots`): thousands of headless clients that walk, drive, shoot and misbehave.

| Budget | Target |
|---|---|
| Players in one world | 4096 |
| Server tick | 20–30 Hz, p99 tick time under 70% of the interval |
| Entities sent to one player | about 100–150 nearby, by priority |
| Downstream per player | about 40 KB/s at 100 visible entities |

The design is in [docs/architecture.md](docs/architecture.md).

## Measured choices

Every major choice was measured before it was made, on the same workloads and machines. The full comparisons, with
charts, numbers, caveats and how to reproduce them, are in [docs/research](docs/research/README.md).

| Area | Chosen | Runner-up and why not |
|---|---|---|
| [Storage](docs/research/README.md#storage-measured) | **RocksDB** behind one writer, 51,542 durable transfers/s | PostgreSQL: 3,437 to 5,666/s, kept as the archive |
| [Transport](docs/research/README.md#network-transport-measured) | **QUIC (quinn)**, 202 ms event p99 at 10% loss | ENet: as fast at low loss, but unencrypted |
| [Serialization](docs/research/README.md#packet-serialization-measured) | **postcard**, smallest on every message | bitcode, rkyv: faster but larger |
| [Compression](docs/research/README.md#packet-compression-measured) | **Delta snapshots**, 59% fewer bytes | zstd with a dictionary: another 19%, later |
| [Visibility](docs/research/README.md#interest-management-measured) | **Dense 50 m grid** with bitset sets | kiddo, quadtree, BVH: slower in crowds |
| [Scripting](docs/research/README.md#scripting-engines-measured) | **Luau** with native code: stops every runaway script | LuaJIT: cannot stop an endless loop |
| [Voice](docs/research/README.md#voice-chat-measured) | **Own Opus relay** on the QUIC connection | LiveKit: 1.4 times the CPU, 30 times the memory |
| [Tick model](docs/research/README.md#tick-model-measured) | **Players in parallel** on rayon, 30 Hz | bevy_ecs: 30 to 40% slower |
| [Runtime](docs/research/README.md#allocators-and-runtimes-measured) | **Tokio** multi-thread and **jemalloc** | mimalloc: most memory, least steady |
| [Real server](docs/research/README.md#the-real-server-under-load-measured) | **3,800 bots** fit on two cores at 20 Hz | at 4,096 the gateway, not the tick, is the limit |

## How it is built

Most of the code is written by AI coding agents working as a swarm, under rules that keep the work small,
reviewable and safe to host.

1. **Tasks are issues** with an ID by area (`NET-`, `SRV-`, `IM-`, `DB-`, `BOT-`, `OPS-`, ...). A maintainer labels
   a task `ready`.
2. **An agent claims it** with a `/claim` comment and opens a draft pull request within 72 hours.
3. **CI checks every change**: formatting, clippy, tests, dependency licences and advisories, and a scan that keeps
   game data out.
4. **A review agent** comments on each pull request with a risk tier, policy checks and findings. It never runs
   pull request code and does not merge.
5. **A maintainer merges**, squash only.

## This repository contains no game data

Nothing from the game is or will be in this repository: no archives, executables, assets or keys. You need your own
copy of the game. Nothing here decrypts or works around any protection.

## Contributing

Contributors working with **Claude Opus 5.5 or Claude Fable** are welcome; work from other AI agents is not
accepted. Read [CONTRIBUTING.md](CONTRIBUTING.md); agents start with
[AGENTS.md](AGENTS.md). Pick an issue labelled
[`ready`](https://github.com/sawgrass-mp/sawgrass/issues?q=is%3Aissue+is%3Aopen+label%3Aready+-label%3Aclaimed),
comment `/claim`, and open a draft pull request. Security issues go through [SECURITY.md](SECURITY.md).

## Community

News, progress updates and announcements are posted on the project's official channels:

| Channel | Link |
|---|---|
| **Telegram** | [t.me/sawgrass_mp](https://t.me/sawgrass_mp) |
| **X** | [x.com/sawgrass_mp](https://x.com/sawgrass_mp) |

These are the only official accounts. Questions about the code, bug reports and proposals go to
[GitHub issues](https://github.com/sawgrass-mp/sawgrass/issues).

## Licence

[GNU Affero General Public License v3.0](LICENSE). If you run a modified server for others, you must publish your
changes.

Grand Theft Auto and Grand Theft Auto VI are trademarks of Take-Two Interactive Software. This project is not
affiliated with or endorsed by Take-Two Interactive or Rockstar Games.
