# Anatolii Osetsymskyi

_Rust core engineer and team lead, blockchain. Rust/C++/Go developer from Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network) I lead the Rust client team (5–8 engineers) that builds [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). Fuel mainnet has run on them since October 2024 and carries about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)). I designed its forkless upgrades (36 mainnet upgrades, no halt) and its RocksDB storage.
In blockchain since 2018; at Fuel since 2022.
In 2025–2026, I built the backend of [o2](https://o2.app), the order-book exchange on Fuel, with over $1.7B traded ([DefiLlama](https://defillama.com/dexs/o2-exchange)).
I'm looking for a principal engineer role: designing, prototyping and benchmarking systems, making technical decisions, and being the person engineers come to with design questions, rather than managing people.

## 🔧 Skills

- **Rust** (main): node clients, virtual machines, RocksDB storage, parallel transaction execution, order-book exchange backends, proc-macro DSLs (ink!).
- **C/C++**, **Go**, **TypeScript/JavaScript**.

## 💼 Work experience

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – Present)_

I joined as a Rust Core Blockchain Developer and was promoted to Rust Core Team Lead of the client team after 9 months.

As a developer, I:
- Designed and implemented forkless upgrades of the chain ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)), with an on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707), a [node](https://github.com/FuelLabs/fuel-core/pull/1716) that runs the state transition as WASM, and [compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) between old and new node versions. Mainnet has applied 36 upgrades this way (25 state-transition, 11 consensus-parameter) without a halt.
- Built [o2](https://o2.app)'s backend, including the chain-event indexer, order-book state and balance simulation, the service that builds and submits its on-chain transactions and manages their coins, the RocksDB storage layer and the Rust client. About two-thirds of its current Rust code is still mine. It syncs chain events at ~1.2k blocks per second, and my latency work brought a co-located client's pre-confirmation to 10–20 ms after submitting its trade.
- Changed `fuel-core` for o2. Its client now [reuses pooled connections instead of a TCP+TLS handshake per subscription](https://github.com/FuelLabs/fuel-core/pull/3313), so the submitted status arrives a few ms after submit instead of 70–100 ms.
- Designed the scheduler for Fuel's parallel executor. The transaction pool tracks each pending transaction's contract reads and writes and gives the longest chain of writes to one contract its own worker. In simulation with 8 workers it reached 7.4–7.9× over sequential execution on Zipf-skewed, mixed and evenly spread o2 workloads, where `fuel-core`'s current scheduler reaches 1.6–2.6×. In a local benchmark on [a `fuel-core` branch](https://github.com/FuelLabs/fuel-core/commits/feat/lane-scheduler-primary-selection?author=xgreenx), the parallel executor with it fit about 2,800 of o2's orders into each one-second block on 8 workers, with the block gas limit raised 8× to match, against about 400 sequentially, whose blocks were already gas-full. At an equal load of 4,000 orders, the median time to pre-confirmation fell from 672 ms to 84 ms. It was planned for mainnet, and stayed on the branch when company priorities moved me to other work.
- Designed block compression for the DA layer, which shrinks mainnet blocks about 2.7×, and Dentosal [implemented it](https://github.com/FuelLabs/fuel-core/pull/1609). I wrote the [example](https://github.com/FuelLabs/fuel-vm/commit/54a3d65e1f9d7ec655dc1e51b3f82370eb807af2) behind its trait API and [split it into compression, decompression and registry](https://github.com/FuelLabs/fuel-core/pull/2257).
- Built the first ZK prototype of Fuel's fault proving ([prover-poc](https://github.com/FuelLabs/prover-poc)): `fuel-core`'s own executor, [built as `no_std`](https://github.com/FuelLabs/fuel-core/pull/2040), executes a block from a running node inside the SP1 zkVM, which then proves it in about an hour on a CPU, or roughly half a minute on SP1's prover network.
- Made sync 12× faster (2M blocks in 20 minutes instead of 4 hours) by [fetching the next block batches from peers while the current batch executes](https://github.com/FuelLabs/fuel-core/pull/1916).
- Made object loads 2× faster with [an LRU cache of uncompressed rows](https://github.com/FuelLabs/fuel-core/pull/1141), and cut contract deserialization from 53% to 10% of load time with an `OptimizedContract` wrapper. Split the node's RocksDB storage into [on-chain, off-chain and relayer databases](https://github.com/FuelLabs/fuel-core/pull/1629) and added [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) to re-execute past blocks.
- Halved the nodes a [Sparse Merkle tree update](https://github.com/FuelLabs/fuel-vm/pull/784) reads, and made [writes skip the old value](https://github.com/FuelLabs/fuel-vm/pull/783) (30% fewer storage reads on testnet). Made [receipts' byte fields](https://github.com/FuelLabs/fuel-vm/pull/971) serialize 40× faster in postcard and bincode and decode 200× faster in the canonical encoding.
- In [TxPool v2](https://github.com/FuelLabs/fuel-core/pull/2162), wrote the fuzzer that builds random graphs of dependent transactions, moved the collision and dependency checks from storage into the pool, and made the pool reject diamond dependencies.
- Made the block producer [count the gas transactions actually use, not their limit, so more fit in a block](https://github.com/FuelLabs/fuel-core/pull/1220) and [pay block fees to a contract the producer sets instead of an address](https://github.com/FuelLabs/fuel-core/pull/1407), and added [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074).

As the team lead, I:
- Led the team that shipped `fuel-core` for the mainnet launch, then the network upgrades that added ZK opcodes, a new transaction pool and a block producer that emits pre-confirmations.
- Set the client team's roadmap and priorities with the CTO, and sometimes the CEO, and planned its headcount: my delivery estimates for each feature decided when we hired.
- Run the team day to day (board and issues, 1:1s, retros). The engineers reported to me, and I decided their raises, then took them for approval to the CTO and the manager working with the CTO.
- Share PagerDuty on-call for the live networks with the monitoring and DevOps teams. Fixed forks, high CPU use and missed transactions, and debugged the transaction pool and GraphQL API from user reports.
- Initiated the restructuring of `fuel-core`; the team moved it to the ports-and-adapters architecture Voxelot proposed ([RFC](https://github.com/FuelLabs/fuel-core/pull/663), [migration](https://github.com/FuelLabs/fuel-core/pull/839)).
- Reworked or simplified 25 of my colleagues' PRs in review by opening a PR against the author's branch for them to finish, for example [the balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [the coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) and [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419). In all, I reviewed nearly 1,000 PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user).
- Interviewed every engineer who joined the team, and sat on the hiring panel for a manager working with the CTO.

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

WASM smart contracts and ink! itself on Polkadot, for Supercolony and its portfolio companies.
- Built [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts), the first library of standard WASM contracts in the Polkadot community (OpenZeppelin for ink!).
- Simplified ink!'s [storage](https://github.com/use-ink/ink/pull/1331) syntax and [extracted the contract's push and pull from its dispatch](https://github.com/use-ink/ink/pull/1174) to shrink contracts.
- Proposed how ink!'s metadata could [include events defined in other crates](https://github.com/use-ink/ink/issues/809#issuecomment-968036080), with [an example](https://github.com/xgreenx/ink-metadata).
- Co-wrote the [Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-22.md), [Non-Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-34.md) and [Multi token](https://github.com/w3f/PSPs/blob/master/PSPs/psp-37.md) standards for WASM smart contracts.
- Ported two large projects (30+ contracts) from Solidity to ink!.
- Made the Graph indexer for PancakeSwap 25× faster, to keep up with BNB Smart Chain.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_

Decentralized storage (DFMS, in Go) on a blockchain (C++) with WASM smart contracts (Rust, AssemblyScript).
- Made DFMS execution parallel through a new event system that locks only the data each execution touches, with a consensus of executors for non-deterministic operations such as HTTP requests.
- Designed the storage protocol between users and storage providers, with the blockchain plugins for it (like Cosmos modules, in C++).
- Made the unconfirmed-transaction cache 2× faster.
- Wrote the [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) for smart contracts in TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_

Customized the NEM blockchain through plugins, and integrated it with IoT.
- Built a performance-testing framework with metrics for the blockchain; with it, made common transactions 3× and custom transactions 1.5× faster.
- Built the first version of the DFMS, integrated with the blockchain through new plugins; refactored its [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk) to match.
- Wrote a C++ SDK and examples for IoT devices to interact with the NEM and ProximaX blockchains.

**Earlier** _(2015 – 2018)_
- **Junior Haxe/C++ Developer**, [The Product Engine](https://www.productengine.com) _(2016 – 2018)_: a new UI for DVRs; halved the app's memory use by removing leaks in image loading and caching.
- **Junior C++/Qt Developer**, [ODISW](http://sprut-ow.net) _(2016)_: city lighting management for several cities in Ukraine, with a new remote terminal for its electric control system.
- **Junior Swift/Objective-C Developer**, freelance _(2015 – 2016)_: an iOS app managing surveillance cameras via FFmpeg.

## 📖  Education
**Master's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2018 – 2020)_

**Bachelor's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2014 – 2018)_

## 🏆 Accomplishments

**Desktop Sharing Application** _(2019)_ <br>
Developed an analog of TeamViewer for local usage called [Desktop Sharing](https://github.com/xgreenx/desktop-sharing)
via go-libp2p, cgo, and FFmpeg.

**24th place, ACM ICPC SEERC 2017** (team [ONU_Luckomotive](https://icpc.global/regionals/finder/SEERC-2017/standings))

**Solved many programming olympiad problems** _(2016-2017)_ <br>
To improve my skill in olympiad programming solved many problems on different online platforms for training:
- [Timus](http://acm.timus.ru/author.aspx?id=189179)
- [Codeforces](http://codeforces.com/profile/xgreenx9999)
- [E-olymp](https://www.e-olymp.com/ru/users/XGreenX99)

## 👤 About
I have an inquisitive mind and enjoy solving different problems. I like to come up with a solution to the problem,
implement it and watch how well it works :)

In my free time, I like to spend time with friends playing board games 🎲 and computer games 👾.
Like everything related to mathematics :)

I put "=)", ":)" or "=D" everywhere in my messages =D. Always in a good mood :)