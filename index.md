# Anatolii Osetsymskyi

_Rust core engineer, Ethereum L2: node client, VM, parallel execution. Rust/C++/Go developer from Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network), an Ethereum L2, I designed the chain's forkless upgrades (36 mainnet upgrades, no halt) and `fuel-core`'s RocksDB storage, and I lead the Rust client team (5–8 engineers) that builds [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). Fuel mainnet has run on them since October 2024 and carries about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)).

In blockchain since 2018; at Fuel since 2022, where I'm `fuel-core`'s [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors).

In 2025–2026, I built the backend of [o2](https://o2.app), the order-book exchange on Fuel, with over $1.7B traded ([DefiLlama](https://defillama.com/dexs/o2-exchange)).

I'm looking for a principal engineer role as an individual contributor. I want to design and benchmark systems myself and be the one engineers bring design questions to.

## 🔧 Skills

- **Protocol**: forkless upgrades (WASM state transition), parallel-execution scheduling, ZK proving of block execution (SP1), DA block compression, transaction pools, block sync, RocksDB storage.
- **Rust** (main): node clients, virtual machines, order-book exchange backends, proc-macro DSLs (ink!).
- **C/C++**, **Go**, **TypeScript/JavaScript**.

## 💼 Work experience

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – Present)_

I joined as a Rust Core Blockchain Developer and was promoted to Rust Core Team Lead of the client team after 9 months.

As a developer, I:
- Designed and built forkless upgrades of the chain ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)), with an on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707), a [node](https://github.com/FuelLabs/fuel-core/pull/1716) that runs the state transition as WASM, and [compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) between old and new node versions. Mainnet has applied 36 upgrades this way (25 state-transition, 11 consensus-parameter) without a halt.
- Built [o2](https://o2.app)'s backend: its chain-event indexer, order-book and balance simulation, transaction submitter with coin management, RocksDB storage and Rust client. About 80% of its Rust code through September 2026 is mine. It syncs chain events at about 1,200 blocks a second, and after my latency work a co-located client got pre-confirmation 10–20 ms after submitting. In `fuel-core`, I added [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) and made its client [reuse pooled connections for subscriptions](https://github.com/FuelLabs/fuel-core/pull/3313), cutting o2's wait for a transaction's submitted status from 70–100 ms to a few ms.
- Cut syncing 2M blocks from 4 hours to 20 minutes (12×). The node used to fetch a batch of blocks and wait for it to execute before requesting the next; I [made fetching run ahead of execution](https://github.com/FuelLabs/fuel-core/pull/1916).
- Designed the node's RocksDB storage: [typed tables over the key-value store](https://github.com/FuelLabs/fuel-core/pull/1576) and [a separate database each for on-chain, off-chain and relayer data](https://github.com/FuelLabs/fuel-core/pull/1629). Added [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) to re-execute past blocks, and [a row cache](https://github.com/FuelLabs/fuel-core/pull/1141) that made object loads 2× faster.
- Block compression for the DA layer is my design (the doc is internal); Dentosal [implemented it](https://github.com/FuelLabs/fuel-core/pull/1609). On mainnet it makes blocks 2.6× smaller, and after gzip Fuel still posts about 3× fewer bytes to EigenDA than gzip alone, about 84 GB less a month. I sketched its `Compressible` and `Compressor` traits in a [test playground](https://github.com/FuelLabs/fuel-vm/commit/54a3d65e1f9d7ec655dc1e51b3f82370eb807af2) and [split it into compression, decompression and registry](https://github.com/FuelLabs/fuel-core/pull/2257).
- Designed the scheduler for Fuel's parallel executor: the transaction pool tracks each pending transaction's contract reads and writes and gives the longest chain of writes to one contract its own worker. On a local node with 8 workers and the block gas limit raised 8×, the parallel executor with it executed about 2,800 o2 orders per one-second block, against about 400 sequentially. At an equal load of 4,000 orders, it committed 1,670 orders a second against 840 with the parallel executor's existing scheduler, and the median time to pre-confirmation fell from 646 ms to 84 ms. It was planned for mainnet and is on [a `fuel-core` branch](https://github.com/FuelLabs/fuel-core/commits/feat/lane-scheduler-primary-selection?author=xgreenx), unmerged.
- Built the first ZK prototype of Fuel's fault proving ([prover-poc](https://github.com/FuelLabs/prover-poc)). It runs `fuel-core`'s own executor, [made `no_std`](https://github.com/FuelLabs/fuel-core/pull/2040), inside the SP1 zkVM on a block from a running node. Proving one block takes about an hour on a CPU, or roughly half a minute on SP1's prover network.
- In TxPool v2, wrote [the fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) that builds random graphs of dependent transactions, [moved the collision and dependency checks](https://github.com/FuelLabs/fuel-core/pull/2162/commits/47ebb4cbd5975e01f84a58af733aacdf38215d71) from storage into the pool, and [made the pool reject diamond dependencies](https://github.com/FuelLabs/fuel-core/pull/2162/commits/a540eda40a09f6616d9f888d244e3a00daefe355).

As the team lead, I:
- Set the client team's roadmap and priorities with the CTO, and sometimes the CEO, and planned its headcount: my delivery estimates for each feature decided when we hired.
- Led the team that shipped `fuel-core` for the mainnet launch, then the network upgrades that added ZK opcodes, a new transaction pool and a block producer that emits pre-confirmations.
- Share PagerDuty on-call for the live networks with the monitoring and DevOps teams. Fixed forks, high CPU use and missed transactions, and debugged the transaction pool and GraphQL API from user reports.
- Run the team day to day (board and issues, 1:1s, retros). The engineers reported to me, and I decided their raises, which went to the CTO for approval.
- Initiated the restructuring of `fuel-core`; the team moved it to the ports-and-adapters architecture Voxelot proposed ([RFC](https://github.com/FuelLabs/fuel-core/pull/663), [migration](https://github.com/FuelLabs/fuel-core/pull/839)).
- Interviewed every engineer who joined the team, and sat on the hiring panel for a manager working with the CTO.
- On 25 of the nearly 1,000 PRs I reviewed in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user), I opened a PR against the author's branch with a rework for them to finish, for example [the balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [the coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) and [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

WASM smart contracts and ink! itself on Polkadot, for Supercolony and its portfolio companies.
- Built [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts), the first library of standard WASM contracts in the Polkadot community (OpenZeppelin for ink!). ArtZero, RMRK, Phala, Starlay Finance and Astar built contracts on it, and its crates have over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- Simplified ink!'s [storage](https://github.com/use-ink/ink/pull/1331) syntax and [extracted the contract's push and pull from its dispatch](https://github.com/use-ink/ink/pull/1174) to shrink contracts.
- Proposed how ink!'s metadata could [include events defined in other crates](https://github.com/use-ink/ink/issues/809#issuecomment-968036080), with [an example](https://github.com/xgreenx/ink-metadata).
- Co-wrote the [Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-22.md), [Non-Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-34.md) and [Multi token](https://github.com/w3f/PSPs/blob/master/PSPs/psp-37.md) standards for WASM smart contracts.
- Ported two large projects (30+ contracts) from Solidity to ink!.
- Sped up PancakeSwap's indexer on The Graph 25× so it kept up with BNB Smart Chain.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_

Decentralized storage (DFMS, in Go) on a blockchain (C++) with WASM smart contracts (Rust, AssemblyScript).
- Made DFMS execution parallel through a new event system that locks only the data each execution touches, with a consensus of executors for non-deterministic operations such as HTTP requests.
- Designed the storage protocol between users and storage providers, with the blockchain plugins for it (like Cosmos modules, in C++).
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

**Solved many programming olympiad problems** _(2016–2017)_ <br>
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