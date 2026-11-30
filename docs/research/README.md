# Measured choices

Every major technical choice in Sawgrass was measured before it was made. This page collects the comparisons that
used to be in the README: what was compared, what won and why. Each section links to its full results, method and
how to reproduce them.

| Choice | Chosen | Section |
|---|---|---|
| Roleplay storage | RocksDB behind one writer in the world server | [Storage](#storage-measured) |
| Network transport | QUIC through quinn | [Transport](#network-transport-measured) |
| Packet serialization | postcard | [Serialization](#packet-serialization-measured) |
| Packet compression | Delta snapshots, no general compressor | [Compression](#packet-compression-measured) |
| Interest management | Dense 50 m grid with bitset visible sets | [Visibility](#interest-management-measured) |
| Scripting engine | Luau with native code | [Scripting](#scripting-engines-measured) |
| Voice chat | Own Opus relay on the QUIC connection | [Voice](#voice-chat-measured) |
| Tick model | hecs, per-player work in parallel on rayon, 30 Hz | [Tick model](#tick-model-measured) |
| Allocator and runtime | jemalloc, Tokio multi-thread | [Runtime](#allocators-and-runtimes-measured) |
| The real server under load | 3,800 bots fit on two cores; at 4,096 the gateway is the limit | [Load](#the-real-server-under-load-measured) |

## Storage, measured

Roleplay state with money in it needs storage that is both reliable and fast: money is never created or lost,
and a change the server has confirmed survives a crash. We measured eleven designs on the same money ledger, with
the same rules and load, counting a transfer only once it was written to disk.

<p align="center"><img src="../assets/storage.svg" alt="Durable money transfers per second at 64 callers: own log in the server 72,781; RocksDB in the server, chosen, 51,542; Fjall 43,836; LMDB 36,968; redb 29,142; SQLite FULL 24,042; SpacetimeDB 11,352; PostgreSQL 5,666 and 3,437" width="100%"></p>

**We chose RocksDB behind one writer in the world server** ([ADR 0003](../adr/0003-in-memory-roleplay-state.md)).
The server keeps roleplay state in memory, one writer applies every change, and each batch of changes is one
RocksDB write flushed to disk before anyone gets a reply. PostgreSQL stays as an archive for history and admin
queries.

| Design | Durable transfers/s | Over 5 minutes (p99) | Why or why not |
|---|---:|---:|---|
| Own log in the server | 72,781 | 73,828 (1.4 ms) | Fastest, but we would have to build and maintain a storage engine. Kept as a later optimisation. |
| **RocksDB in the server** | **51,542** | **55,480 (1.9 ms)** | **Chosen**: fastest proven engine, about 45 times the expected peak load. |
| Fjall in the server | 43,836 | 40,107 (3.2 ms) | Pure Rust, but slower and far younger. First fallback. |
| LMDB in the server | 36,968 | 32,941 (3.7 ms) | Mature, but slower and needs a fixed maximum size. |
| redb, SQLite in the server | 24,042 to 29,142 | not run | About half of RocksDB or less. |
| SpacetimeDB | 11,352 | not run | About 4.5 times slower, extra network hop, licence allows one production instance. |
| PostgreSQL | 3,437 to 5,666 | not run | Under 1,000 on one hot wallet. Kept as the archive. |

- Speed comes from the design, not the database: one writer with state in memory and one disk flush per batch was
  2 to 20 times faster than any database server.
- In 21 kill -9 tests under load (our own log, RocksDB, Fjall, LMDB, redb, SQLite), no confirmed transfer was lost.
  RocksDB dropped only an unconfirmed, cut-off last batch, and refused to start on any damaged record, even the
  last one; then an operator restores from the second machine's copy.
- Not ranked: SQLite's fast mode (`synchronous=NORMAL`) can lose confirmed transfers on a power cut, and TigerBeetle
  could only run in development mode here, without the Direct I/O it relies on.
- Caveats: one 4-core VM; single runs with up to 20% spread; process kills, not power cuts; the copy to a second
  machine and the PostgreSQL archive are not built yet.

Full results, crash tests, licences, the reasoning for each option and how to reproduce:
[spacetimedb-vs-postgresql](spacetimedb-vs-postgresql/).

## Network transport, measured

Players connect to gateways over the network, so the transport decides how fast an event arrives when packets are
lost, and how much CPU 4096 connections cost. We ran the same server and clients over five transports, through the
same lossy link, and with 1,000, 2,048 and 4,096 players at 20 Hz.

<p align="center"><img src="../assets/transport.svg" alt="Reliable event p99 at 1, 5 and 10 percent loss: quinn 102, 151 and 202 ms; GameNetworkingSockets 161, 221, 313; ENet 100, 151, 1096; renet 341, 643, 844. Server CPU with 1000 players: quinn 0.77 cores, GameNetworkingSockets 0.56, ENet 0.18, renet 0.99, plain UDP 0.11" width="100%"></p>

**We keep QUIC through quinn**, as [../architecture.md](../architecture.md) planned: unreliable datagrams for
movement and snapshots, streams for reliable events.

| Transport | Encrypted | Reliable event p99, 1% / 5% / 10% loss | Server CPU, 1,000 / 4,096 players | Why or why not |
|---|---|---:|---:|---|
| **QUIC (quinn)** | **yes** | **102 / 151 / 202 ms** | **0.77 / 1.94 cores** | **Chosen**: fastest encrypted transport under loss, multi-threaded, held 4,096 with everything delivered, no connection limit. |
| GameNetworkingSockets | yes | 161 / 221 / 313 ms | 0.56 / not established | Slower under loss; received only 68% of client messages at 2,048; C++ build. |
| ENet | no | 100 / 151 / 1,096 ms | 0.18 / 0.80 | Tied with quinn at 1% and 5% loss and cheaper, but no encryption, 4,095 peers per host, slow at 10% loss. |
| renet | insecure mode here | 341 / 643 / 844 ms | 0.99 / not established | 300 ms resend by default; about one core per 1,000 players; 1,024 clients per server. |
| Plain UDP | no | none | 0.11 / 0.43 | The floor: reliability and encryption would be ours to build. |

- Every transport answered in under half a millisecond without loss, so latency does not separate them; behaviour
  under loss and CPU do.
- quinn's price is CPU, 4.5 to 7 times plain UDP per player: about 1.9 cores of this VM for 4096 players, spread
  over the 3 to 4 gateways the architecture plans.
- Caveats: one 4-core VM with server and clients together; loss from our own relay (random, no bursts); single
  runs; default settings for every library. For renet and GNS at 4,096 the server or load generator cores were
  saturated, so their limits there are not established.
- Checked on the real server under the load-test bots: quinn spent 0.49 cores for 1,000 players and 0.86 for 2,000
  in a dense crowd, 4.7 to 9.4 µs per datagram against this harness's 7.9 to 12.8, so the choice holds
  ([load-test-bots](load-test-bots/README.md)).

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/network-transport](network-transport/).

## Packet serialization, measured

Every snapshot and event is encoded on one side and decoded on the other, so the format decides how many bytes a
gateway sends and what hostile bytes can do to the server. We encoded the game's own messages (a 100-entity
snapshot, client state, a chat line, a script event) in five formats, timed them, and fed each 400,000 random and
corrupted inputs.

<p align="center"><img src="../assets/serialization.svg" alt="Snapshot of 100 entities: postcard 1,985 bytes and 8.0 microseconds to encode and decode; current hand-written 2,309 bytes, 2.8 microseconds; bitcode 2,413, 0.8; rkyv 2,848, 0.5; FlatBuffers 2,856, 0.6" width="100%"></p>

**We chose postcard**, with the quantized values `sawgrass-protocol` already defines.

| Format | Snapshot, 100 entities | Encode + decode | Why or why not |
|---|---:|---:|---|
| **postcard** | **1,985 B** | **8.0 µs** | **Chosen**: smallest on every message, stable documented wire format, plain serde derive. |
| Current hand-written | 2,309 B | 2.8 µs | 16% larger, and every new message needs its own encoder and decoder. |
| bitcode | 2,413 B | 0.8 µs | Fast, but larger here and its format may change between major versions. |
| rkyv (validated) | 2,848 B | 0.5 µs | Fastest, zero-copy, but 43% larger snapshots and up to 3.7 times larger events. |
| FlatBuffers (verified) | 2,856 B | 0.6 µs | Zero-copy across languages, which we do not need; largest messages and a code generator. |

- Bandwidth is what limits a gateway: at 4096 players postcard saves about 27 MB/s of outgoing traffic over the
  current code, and its extra encode and decode time costs about 0.3 cores across all gateways.
- No format panicked or ran out of memory on any of the 400,000 hostile inputs. Every format accepts some
  corrupted packets as valid, so integrity comes from QUIC's authenticated encryption.
- Caveats: one 4-core VM; single-threaded microbenchmarks on one pinned core with warm caches; delta compression
  and bit packing, which shrink snapshots more than any format, were not measured.
- Checked on snapshots recorded from the real server under the load-test bots: postcard was 17% smaller than the
  current format (1,466 against 1,772 bytes), so the choice holds.

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/packet-serialization](packet-serialization/).

## Packet compression, measured

Snapshots are most of what a gateway sends, so we measured how to make them smaller: general compressors (LZ4,
zstd with and without a trained dictionary) and delta encoding against the last snapshot each client acknowledged,
on 38,400 snapshots from a simulated city block, with quinn sending them to 2,048 and 4,096 players.

<p align="center"><img src="../assets/compression.svg" alt="Bytes on the wire per snapshot: whole snapshot 2,073 bytes in 2 datagrams; whole with zstd and a dictionary 1,910 in 2; delta 859 in 1; delta with zstd and a dictionary 710 in 1. Gateway CPU at 2,048 players: 1.63, 2.05, 1.40 and 1.51 cores" width="100%"></p>

**We chose delta encoding**, with no general compressor for now.

| Snapshot of 100 entities | Payload | Datagrams | Encode | Why or why not |
|---|---:|---:|---:|---|
| Whole, postcard (NET-4) | 1,935 B | 2 | 5.7 µs | Twice the packets of a delta. |
| Whole + LZ4 or zstd | 1,757 to 1,927 B | 2 | 7.5 to 32 µs | Quantized values barely compress; still two datagrams. |
| **Delta** | **793 B** | **1** | **4.0 µs** | **Chosen**: 59% fewer bytes, half the packets, cheapest to encode. |
| Delta + zstd with dictionary | 644 B | 1 | 7.2 µs | Another 19%; waits for real traffic to train the dictionary on. |

- One datagram instead of two cut quinn's CPU by 11% at 2,048 players; 9% fewer bytes in two datagrams saved
  nothing measurable. With encoding included, delta was the cheapest pipeline in total.
- Loss barely matters: each client state acknowledges the newest snapshot, so at 10% loss deltas grew by 1%.
- Small messages (client state, chat, events) grew by 4 to 5 bytes with every compressor, so they stay
  uncompressed. No decoder crashed on 1.6 million random and corrupted packets.
- Caveats: simulated traffic, not the game's; one 4-core VM; at 4,096 players server and load generator were both
  near their cores, so CPU is compared at 2,048.
- Checked on snapshots recorded from the real server under the load-test bots: delta encoding saved 76% (355 against
  1,466 bytes), and zstd with a dictionary another 22%, about as in the simulation, so it stays out for now.

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/packet-compression](packet-compression/).

## Interest management, measured

Every tick the server finds what each of 4096 players can see. We measured the current grid against a dense grid,
a quadtree, a BVH and ready-made trees (rstar, kiddo), with players spread out and in roleplay's worst case: 2,048
players inside 60 m, and 512 standing on one spawn point.

<p align="center"><img src="../assets/visibility.svg" alt="Tick p99 at 4096 players, one thread. Worst crowd, 2,048 players in 60 m: server today 95.5 ms; today's grid with bitset sets 25.2; dense grid 50 m with bitset sets 23.5; kiddo 31.1; quadtree 33.0; BVH 33.0; rstar 93.5. Spread over 3 km: 13.4, 8.7, 6.5, 8.4, 10.9, 9.9 and 13.2 ms" width="100%"></p>

**We chose a dense 50 m grid rebuilt every tick, with visible sets stored as bitsets.**

| All 4096 visible sets, one thread | 2,048 in 60 m | Spread over 3 km | Why or why not |
|---|---:|---:|---|
| Server today: hashed grid, sorted sets | 72.3 ms | 9.4 ms | Sorting and searching the sets is most of the crowd's cost. |
| Today's grid + bitset sets | 15.8 ms | 6.7 ms | The bitsets alone fix the crowd; the grid is slower spread out. |
| **Dense grid 50 m + bitset sets** | **16.0 ms** | **4.6 ms** | **Chosen**: fastest or tied everywhere, no failure path, no dependency. |
| kiddo, quadtree, BVH + bitset sets | 20.0 to 23.8 ms | 6.4 to 8.3 ms | Slower in crowds; kiddo's mutable tree refused the spawn point. |
| rstar + bitset sets | 52.3 ms | 11.2 ms | Built for rectangles and inserts, not points that all move. |

- On four threads the dense grid took 7.5 ms (p99 16) in the 2,048 crowd, against 38 ms (p99 54) for today's code.
- Every index matched brute force exactly on 70,320 viewer positions; only kiddo's `MutableKdTree` failed, on 33
  or more players at one coordinate.
- The bitsets need dense entity slots that are cleared from every set before reuse; the server's ids today come
  from a counter that never reuses them, so the follow-up task adds slots first.
- Caveats: simulated movement, players only, one shared 4-core VM, interest management alone, not the whole tick.
- Checked with the load-test bots' movement: the dense grid was 1.8 to 2.8 times faster than today's code. In the real
  server visible sets were a quarter of the tick in a crowd, so the grid alone is not enough there
  ([load-test-bots](load-test-bots/README.md)).

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/visibility-index](visibility-index/).

## Scripting engines, measured

Game modes are scripts that server owners and modders write, so the engine decides how much roleplay logic fits in a
tick and whether one broken script can hang or crash the server. We ran the same roleplay resource (a zone check per
player, chat commands that move money, a payday, an inventory) in nine engine setups and tried to break each with an
endless loop, a long call into the string library, endless allocation, endless recursion and a thrown error.

<p align="center"><img src="../assets/scripting.svg" alt="Script time per tick for 4096 players, one zone check per player: WebAssembly 0.8 ms, V8 1.0, LuaJIT 1.2 (stops neither an endless loop nor a long library call), Luau with native code 6.5, Luau interpreter 15.8, LuaJIT without JIT 11.0 and Lua 5.4 26.3 (neither stops a long library call), QuickJS-ng 37.7, Rhai 282.5 (no total memory cap)" width="100%"></p>

**We chose Luau with native code** ([ADR 0005](../adr/0005-luau-scripting.md)). The data ruled out four engines;
between Luau, JavaScript or TypeScript on V8, and WebAssembly the choice was partly taste and partly what the
client runtime allows, and the maintainer took the recommendation.

| Engine | Zone check | Host call | Stops a script | Memory cap | Why or why not |
|---|---:|---:|---|---|---|
| WebAssembly (wasmtime) | 0.18 µs | 5 ns | yes | exact | Fastest and best isolated, but authors must compile their code (a judgement, not a measurement). |
| JavaScript, V8 | 0.25 µs | 23 ns | yes | soft | Fast; 46 MB binary, 1.5 MB per instance, and its memory cap needs an `unsafe` callback. |
| LuaJIT | 0.30 µs | 36 ns | **no** | exact | Its hook never runs in compiled code or inside a library call: an endless loop or a backtracking `string.find` hangs it. |
| **Luau, native code** | **1.59 µs** | **74 ns** | **yes** | **exact** | **Chosen**: passed every isolation test, the long library call included; sandbox made for game scripts; 3 MB. |
| Lua 5.4 | 6.4 µs | 69 ns | **no** | exact | A backtracking `string.find` hangs it past any deadline; four times slower than Luau on the zone check. |
| QuickJS-ng | 9.2 µs | 144 ns | yes | exact | 3 to 6 times slower than Luau with native code, nothing it lacks. |
| Rhai | 69 µs | 279 ns | yes | none | 4 to 43 times slower than Luau, no cap on total memory. |

- Event-driven roleplay logic is cheap on all of them but Rhai: a chat command took 2.3 µs in Luau, 0.6 µs in V8.
  Work for every player on every tick is where V8 and WebAssembly pull ahead, 1.7 to 12 times.
- Every engine survived deep recursion and a thrown error, and stayed usable after each stopped script. Luau
  checks its deadline inside the pattern matcher; other long library calls (`table.sort` of a huge table) were not
  tested.
- Caveats: one 4-core VM; one core; our own workloads; the client (scripts inside the game on Windows, where a JIT
  may not be allowed) was not measured.

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/scripting-engines](scripting-engines/).

## Voice chat, measured

Roleplay needs proximity voice: a player hears the people near them, their radio channel and their phone call. We
measured our own Opus relay on the QUIC connection against server-side mixing and against LiveKit under the same
load, with 4,096 players in a simulated city at 5, 10 and 20% speaking.

<p align="center"><img src="../assets/voice.svg" alt="Voice server CPU at 4,096 players, 10% and 20% speaking: our relay batched 1.11 and 1.58 cores; one datagram per frame 1.68 and about 3.1 (computed); mixing on the server up to 9.8 and 13.5 cores (computed). Same rooms load at 1,100 and 2,200 players: our relay 0.52 and 0.91 cores, LiveKit 0.83 and 1.41" width="100%"></p>

**We chose our own relay on the QUIC connection**: Opus at 24 kbit/s in 20 ms frames as datagrams, the server
deciding who hears each frame and sending each listener one datagram every 20 ms with everything they hear.

| Option | Server CPU, 4,096 players, 10% / 20% speaking | Same rooms load, 2,200 players | Why or why not |
|---|---:|---:|---|
| **Our relay, batched per listener** | **1.11 / 1.58 cores** | **1.00 cores, 107 MB** | **Chosen**: held 20% speaking with every frame delivered; the server decides who hears; one connection. |
| Our relay, one datagram per frame | 1.68 / about 3.1 (computed) | 0.91 cores, 107 MB | Lowest latency, but 2.6 times the packets; at 20% it would need more than the server's 2 cores. |
| Mixing on the server | up to 9.8 / 13.5 cores (computed) | not run | Encoding a stream per listener costs up to nine times the CPU; a mono mix loses each voice's direction. |
| LiveKit | not established | 1.41 cores, 3.1 GB | 1.4 to 1.6 times the CPU and 30 times the memory; a second connection and a WebRTC stack in the client. |
| mediasoup, Mumble | not run | not run | mediasoup could not be built here; Mumble-style routing by cell sends 8 to 24 times the packets. |

- Packets set the cost: at 4,096 players and 10% speaking, 200,000 voice frames a second leave the server, 2.4
  times the snapshot packets; batching per listener sends 80,000 datagrams for them. Batching adds 0 to 20 ms.
- Voice is light in bytes: 18 MB/s out at 10% speaking, 33 MB/s at 20%, against 165 MB/s for snapshots.
- libopus's in-band FEC added recovery data only when told to expect at least 10% loss; a redundant copy of each
  frame recovered best, for twice the bytes.
- Caveats: one 4-core VM; a simulated city whose hotspots, hearing ranges and radio use are assumptions; at 4,096
  players sending per frame, and LiveKit from 2,200, server or load generator neared their cores; single runs.

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/voice-chat](voice-chat/).

## Tick model, measured

The world server runs every player's movement checks, visible set, roleplay logic and snapshot once per tick. We
measured how to schedule that work: the current loop on one thread, plain arrays without an ECS, zones in
parallel, every player in parallel (on arrays and on hecs) and bevy_ecs, at 30 and 60 Hz, with players spread out,
in a city, and with a quarter of them at one event.

<p align="center"><img src="../assets/tick.svg" alt="Tick p99 at 4,096 players, 30 Hz, a quarter of them at one event: current loop 46.3 ms, plain arrays 42.4, zones 32.5, players in parallel on arrays 12.1, players in parallel on hecs 12.6, bevy_ecs 21.7; budget 23.3 ms. Players within budget in that crowd: 2,048, 2,048, 3,072, 5,120, 5,120 and 4,096" width="100%"></p>

**We chose to keep hecs and run each system's per-player work in parallel with rayon**, applying effects on other
players in one serial, ordered phase, at 30 Hz.

| 4096 players, 30 Hz, 4 cores | City p99 | Crowd p99 | Players within budget, crowd (one run per count) | Why or why not |
|---|---:|---:|---:|---|
| Current loop (hecs, one thread) | 18.7 ms | 46.3 ms | 2,048 | Every crowd tick over the 23.3 ms budget. |
| Plain arrays, one thread | 15.7 ms | 42.4 ms | 2,048 | Up to 7% faster than hecs: not worth a rewrite. |
| Zones in parallel | 5.6 ms | 32.5 ms | 3,072 | A crowd in one zone runs on one thread. |
| **Players in parallel, hecs** | **5.4 ms** | **12.6 ms** | **5,120** | **Chosen**: half the budget in the crowd, same world as one thread, adds only rayon. |
| Players in parallel, plain arrays | 6.0 ms | 12.1 ms | 5,120 | Equal to hecs within noise. |
| bevy_ecs | 15.5 ms | 21.7 ms | 4,096 | 30 to 40% slower, wider tail, 61 crates with proc macros. |

- With 4 threads the median tick was 2.7 times shorter in the city and 3.2 times in the crowd, for 10 to 20% more CPU.
  Every model ended in the same world, bit for bit, on 1, 2 and 4 threads.
- At 60 Hz players in parallel held the city (p99 6.1 of 11.7 ms) but missed 4% of crowd ticks: plan for 30 Hz.
- Visible sets were 70 to 77% of the one-thread tick. IM-2's bitset sets, chosen while this ran, cut that work and
  were not measured here; they make every model faster and leave zones' crowd problem as it is.
- Caveats: one shared 4-core VM with a noisy tail (p99 varied up to 50% between rounds); a synthetic tick without
  scripts, gateways or storage; scaling past 4 cores not measured.

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/tick-model](tick-model/).

## Allocators and runtimes, measured

The allocator and the async runtime sit under every path of the server, so we measured them on three of ours: the
QUIC gateway with 2,048 to 4,096 players, the world tick with 4,096 players, and RocksDB ledger writes. Allocators:
glibc malloc, mimalloc and jemalloc. Runtimes: Tokio (multi-thread, two endpoints, thread per core), smol, and
compio on io_uring with compio-quic.

<p align="center"><img src="../assets/runtime.svg" alt="Reliable event p99 at 2,048 players on 2 cores: Tokio multi-thread 6.9 ms, Tokio thread per core 10.6 ms, smol 35.0 ms, compio 36.7 ms. One server core at 2,048 players: 0.72, 0.73, 0.86 and 0.98 of the core. Tick p50 at 4,096 players: glibc 21.5 ms, mimalloc 19.7 ms, jemalloc 20.2 ms" width="100%"></p>

**We keep Tokio's multi-thread runtime and switch the server binaries to jemalloc.**

| Option | Event p99, 2,048 players | Players per core | Tick p50 | Memory under RocksDB | Why or why not |
|---|---:|---:|---:|---:|---|
| **Tokio, multi-thread** | **6.9 ms** | **3,072** | | | **Chosen**: lowest p99 and most players per core; what the gateway runs today. |
| Tokio, thread per core | 10.6 ms | 2,560 | | | 9% less CPU, but a higher p99 and fewer players per core. |
| smol | 33.8 ms | 2,048 | | | Same quinn code, 40% more CPU; lost clients at 4,096. |
| compio on io_uring | 36.7 ms | 1,536 | | | Slowest gateway at every load; io_uring did not help QUIC here. |
| glibc malloc | | | 21.5 ms | 157 to 172 MB | The fallback: same gateway, slowest tick, twice jemalloc's memory. |
| mimalloc | | | 19.7 ms | 107 to 409 MB | Fastest tick by 3%, but the most memory and the least steady. |
| **jemalloc** | | | **20.2 ms** | **80 to 92 MB** | **Chosen**: never slower, least memory where memory grew. |

- The allocator made no difference to the gateway, and no clear difference to RocksDB throughput in two runs each.
- Players per core: every client connected and every message delivered with p99 under 200 ms, server on one core
  and the load generator on three.
- Caveats: one 4-core VM; runs of 30 to 60 s, so long-run fragmentation is not covered; at 4,096 players on 2
  cores the load generator was at its limit, so those runs rank the runtimes but do not set Tokio's ceiling.

Full results, method, licences, the reasoning for each option and how to reproduce:
[docs/research/allocator-runtime](allocator-runtime/).

## The real server under load, measured

The server and the load-test bots ran on the project's own machines: a 4-core server machine (two cores for the
server, two for local bots) and a second machine sending bots over the network. Bots walk, run and drive in a
1.5 km square, the dense crowd of the plan's gates, at 20 Hz.

<p align="center"><img src="../assets/load.svg" alt="Tick p99 of the real server in a dense crowd at 20 Hz, budget 35 ms: 3,800 players with one gateway thread 23.8 to 24.4 ms; 4,096 players with one gateway thread 28.4 to 30.5 ms, but only 17.6 to 18.6 of 20 snapshots per second delivered; 4,096 players with two gateway threads 38.0 to 39.1 ms with every snapshot delivered" width="100%"></p>

| Players | Gateway threads | Tick p99 (budget 35 ms) | Overruns | Snapshots delivered | Server cores |
|---:|---:|---:|---:|---:|---:|
| 3,800 | 1 | 23.8 to 24.4 ms | 0 | 96 to 99% | 1.41 to 1.42 |
| 4,096 | 1 | 28.4 to 30.5 ms | 0 | 88 to 93% | 1.48 to 1.51 |
| 4,096 | 2 | 38.0 to 39.1 ms | 0 | 100% | 1.85 to 1.86 |

- **3,800 players fit with room to spare**, which meets phase 1's gate (3,000 bots, p99 under 35 ms, on a dedicated
  4-core machine).
- **At 4,096 players the tick is not the limit, the gateway is.** The tick used half a core; the gateway the rest.
  On two cores the server either drops some snapshots or runs over its p99 budget, never over a whole tick.
  A server with more cores gives the gateway threads of its own; the stand could not drive one, so that is not
  measured yet.
- Phase 2's gate (4,096 bots from a second machine) is not met yet: most bots ran on the server's machine, and no
  configuration kept the budget without dropping snapshots.
- Runs with a saturated load generator were thrown out; the page says which and why. The 4,096 runs used the
  server and bots of BOT-6 (#141), not merged at the time.

Full results, method and limits: [docs/research/two-machine-load](two-machine-load/).
