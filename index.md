# Anatolii Osetsymskyi

_Rust core engineer, Ethereum L2: node client, VM, parallel execution. Rust/C++/Go developer from Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network), an Ethereum L2, I designed the forkless upgrades and the node's storage, and I led the Rust client team, 5–8 of Fuel's 50–60 engineers at its peak, behind [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). Mainnet has run on our code since October 2024 and carries about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)).

I've been in blockchain since 2018. I joined Fuel in 2022, and I'm the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) in `fuel-core`.

In 2025–2026 I built the backend of [o2](https://o2.app), the order-book exchange on Fuel. It has traded over $1.7B ([DefiLlama](https://defillama.com/dexs/o2-exchange)).

I don't want to manage people. I like to come up with ideas, design, prototype and benchmark systems, and be the person engineers come to with technical questions. I'm looking for a principal engineer role, remote or in Portugal.

## 🔧 Skills

- **Rust** is my main language. I write node clients, virtual machines, exchange backends and proc macros (ink!) in it.
- On the protocol side I've worked on forkless upgrades, parallel execution, ZK proving of blocks (SP1), DA compression, transaction pools, block sync and RocksDB storage.
- **C/C++** and **Go** I've used in production, and **TypeScript/JavaScript** came with almost every project.

## 💼 Work experience

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

I started as a Rust Core Blockchain Developer and was promoted to Rust Core Team Lead of the client team after 9 months.

As a developer, I:
- Designed and built forkless upgrades for the chain ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)). The state transition runs as WASM, so an on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707) moves every [node](https://github.com/FuelLabs/fuel-core/pull/1716) to the new version, and [compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) check old and new nodes against each other. Before that, each testnet from beta-1 to beta-5 was a new chain. Mainnet launched with them and has had 36 upgrades this way without a halt.
- Built the backend of [o2](https://o2.app) almost alone, from the chain indexer and order-book simulation to the transaction submitter and Rust client. By the end of August 2026, 80% of its Rust code was mine.
- Brought o2's pre-confirmation down to 10–20 ms for a co-located client, counted from sending the trade. Along the way I added [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to `fuel-core` and moved its client to [pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313).
- Made sync 12× faster by fetching the next blocks while the current ones execute ([PR](https://github.com/FuelLabs/fuel-core/pull/1916)).
- Designed the node's RocksDB storage, with [typed tables](https://github.com/FuelLabs/fuel-core/pull/1576) over the key-value store and [separate databases](https://github.com/FuelLabs/fuel-core/pull/1629) for on-chain, off-chain and relayer data. Added [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) for re-executing old blocks and a [row cache](https://github.com/FuelLabs/fuel-core/pull/1141) that made object loads 2× faster.
- Proposed the block compression for our DA layer and wrote its design doc, and Dentosal built it ([PR](https://github.com/FuelLabs/fuel-core/pull/1609)). Later I sketched its trait API in a [playground](https://github.com/FuelLabs/fuel-vm/commit/54a3d65e1f9d7ec655dc1e51b3f82370eb807af2) and did the [split](https://github.com/FuelLabs/fuel-core/pull/2257) into compression, decompression and registry. With it Fuel posts about 3× fewer bytes to EigenDA than with gzip alone.
- Wrote the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) of Fuel's parallel block executor in December 2024. AurelienFT continued on top of it, and the team then built the production one.
- Built a simulator to compare ten scheduling strategies, among them Fuel's existing scheduler, Block-STM and Calvin, on order-book, oracle, swap and other traffic. My rw-lanes gives the longest chain of writes to one contract its own worker. In the run with realistic overhead it led on five of six workloads, and on evenly spread o2 books over eight workers it reached 5.75× against 1.9× for Fuel's existing scheduler.
- Put rw-lanes into `fuel-core`'s transaction pool behind a [flag](https://github.com/FuelLabs/fuel-core/commit/8c27685ee77b2848d3f800cd229515a68095cbeb), and proposed [read-only contract inputs](https://github.com/FuelLabs/fuel-vm/pull/1014) for the VM so transactions that only read a contract can run side by side. On a local node running o2's contracts with 8 workers and an 8× block gas limit, the parallel executor with it fit 2,800–3,100 orders into each one-second block, where sequential execution fit 407–420. With the same executor and load, the existing scheduler committed 840 orders a second and mine 1,670. It was planned for mainnet and sits on a [`fuel-core` branch](https://github.com/FuelLabs/fuel-core/commits/feat/lane-scheduler-primary-selection?author=xgreenx).
- Built the first ZK prototype of Fuel's fault proving ([prover-poc](https://github.com/FuelLabs/prover-poc)). It runs `fuel-core`'s own executor, which I made [`no_std`](https://github.com/FuelLabs/fuel-core/pull/2040), inside SP1 on a block from a running node.
- Wrote the [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for TxPool v2 that builds random graphs of dependent transactions. I also moved the [collision checks](https://github.com/FuelLabs/fuel-core/pull/2162/commits/47ebb4cbd5975e01f84a58af733aacdf38215d71) from storage into the pool and made it refuse [diamond dependencies](https://github.com/FuelLabs/fuel-core/pull/2162/commits/a540eda40a09f6616d9f888d244e3a00daefe355) to keep it simple.

As the team lead, I:
- Planned the client team's roadmap with the CTO, and sometimes the CEO. We decided headcount there too, usually from my estimates of how long each feature would take.
- Led the team through the mainnet launch and the upgrades after it, which brought ZK opcodes, a new transaction pool and pre-confirmations.
- Shared PagerDuty on-call for the live networks with the monitoring and DevOps teams. That meant fixing forks, high CPU use and missed transactions, and digging into user reports about the transaction pool and GraphQL API.
- Ran the team day to day, from the board and issues to 1:1s and retros. The engineers reported to me, and I decided their raises, which went to the CTO for approval.
- Started the `fuel-core` restructuring. I proposed it at a daily sync, Voxelot suggested ports and adapters ([RFC](https://github.com/FuelLabs/fuel-core/pull/663)), and we did the [migration](https://github.com/FuelLabs/fuel-core/pull/839) together on a shared screen, with someone taking over whenever another went to sleep.
- Interviewed every engineer who joined the team, and sat on the panel for a manager working with the CTO.
- Reviewed nearly 1,000 PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user). Sometimes I reworked the change myself as a PR to the author's branch, like the [balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) or [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419), and they finished it.

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

WASM smart contracts and ink! itself on Polkadot, for Supercolony and its portfolio companies.
- Built [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts), the first library of standard WASM contracts in the Polkadot community (OpenZeppelin for ink!). ArtZero, RMRK, Phala, Starlay Finance and Astar built contracts on it, and its crates have over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- Simplified ink!'s [storage syntax](https://github.com/use-ink/ink/pull/1331) and made contracts smaller by splitting [push and pull](https://github.com/use-ink/ink/pull/1174) out of the dispatch.
- Proposed how ink!'s metadata could include [events from other crates](https://github.com/use-ink/ink/issues/809#issuecomment-968036080), with an [example](https://github.com/xgreenx/ink-metadata).
- Co-wrote the [Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-22.md), [Non-Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-34.md) and [Multi token](https://github.com/w3f/PSPs/blob/master/PSPs/psp-37.md) standards for WASM smart contracts.
- Sped up PancakeSwap's indexer on The Graph 25× so it kept up with BNB Smart Chain.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_

Decentralized storage (DFMS, in Go) on a blockchain (C++) with WASM smart contracts (Rust, AssemblyScript).
- Made DFMS execution parallel. A new event system locks only the data each execution touches, and executors reach consensus on non-deterministic calls like HTTP requests.
- Wrote the storage protocol between users and storage providers, plus the C++ blockchain plugins for it (like Cosmos modules).
- Built an [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) so smart contracts could be written in TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_

Customized the NEM blockchain through plugins, and integrated it with IoT.
- Built a performance-testing framework for the blockchain and used it to make common transactions 3× faster.
- Wrote the first version of the DFMS with new chain plugins to connect them, and updated the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk) to match.

**Earlier** _(2015 – 2018)_
- **Junior Haxe/C++ Developer**, [The Product Engine](https://www.productengine.com) _(2016 – 2018)_: a new UI for DVRs. Halved the app's memory use by removing leaks in image loading and caching.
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