# Anatolii Osetsymskyi

_Rust engineer from Ukraine, living in Portugal (Lisbon area). Worked on the VM, the node client and the parallel execution of an Ethereum L2_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

Former team lead of the Rust client team at [Fuel](https://fuel.network), an Ethereum L2. We were 5 engineers on average and 8 at some point, and our work is the node [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and the [specification](https://github.com/FuelLabs/fuel-specs). Today the network does about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)).

Nearly all of them are orders of [o2](https://o2.app), an exchange with an order book. Its backend is my work of 2025–2026.

In blockchains since 2018, and the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) of `fuel-core`.

Now looking for a role, remote or in Portugal. I prefer to write code and to prototype ideas, not to manage people.

## 🔧 Skills

- **Rust** is the language that I prefer the most. I enjoy its features, proc macros, trait system, async syntax, and memory management.
- **C/C++** - my first language from the university. I like its low-level stuff.
- **Golang** - goroutines are a fantastic feature for asynchronous code.
- **JavaScript/TypeScript** - every project that I worked on somehow required the usage of JS.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. The work there was the initial protocol design, the infrastructure, and reviewing most of the stuff in the contracts and the indexer. We launched it in December 2026. Now it is only some final technical decisions.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

Started as a Rust Core Blockchain Developer and was promoted to Team Lead of the client team after 9 months.

**As a developer**

Everything here is my own work, unless it says "we" or names a team.

[o2](https://o2.app): almost the whole backend and the Rust client. Outside traders did over $1.7B of volume there ([DefiLlama](https://defillama.com/dexs/o2-exchange)). There was also a bot that was maintaining a low spread. Before the improvements, o2 could do only 50 orders a second. At the end we achieved 400–500. For that we had a meeting with the compiler team and were discussing what we can improve. One gain was the faster VM, then another was our [gas costs](https://github.com/FuelLabs/chain-configuration/pull/65). It is where removing the Merkle trees helped a lot (my design, implemented by the team). The compiler itself also gave a good gain. More orders per second allowed us to open more markets.

The parallel executor and its scheduler: the design, the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) and the skeleton from which the team continued. The last thing was a new version of the scheduler, done in free time, after a comparison of many algorithms in different scenarios. On a local node the [chosen one](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx) did about two times more orders than the existing one. But we always had some changes in priorities, so it was not on mainnet when I left.

Forkless upgrades, from the design to the [implementation](https://github.com/FuelLabs/fuel-core/pull/1716). Before them, each testnet was just a new chain, because we had a lot of breaking changes. Once we had a more or less stable version, we introduced the upgrades and launched mainnet. Now it is one `Upgrade` transaction, and all nodes use the new state transition function.

Overall there are many more things in the codebase. For example, syncing of 2 million blocks took 4 hours, and [now it is 20 minutes](https://github.com/FuelLabs/fuel-core/pull/1916). Other things:
- The VM is about 30% faster after two or three rounds. In one of them the one big `match` became a [trait](https://github.com/FuelLabs/fuel-vm/pull/904) that is implemented per opcode. Other VMs have a vector of functions for it, but in our case the code is still readable.
- Fault proving, with the whole design of how the games should work and what the roles are. The [initial prototype](https://github.com/FuelLabs/prover-poc) has our executor in SP1.
- Compression for the DA layer started as a design and an example of how it can be done. Then the team [took it into work](https://github.com/FuelLabs/fuel-core/pull/1609).
- [Subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to pre-confirmations. The client also has pooled connections.
- We did research and found that fewer reads of the storage and slots that store more than 32 bytes give a huge win. It is what we implemented, with a proposal of [cold and hot storage charges](https://github.com/FuelLabs/fuel-vm/issues/983). Just the contracts of o2 were not migrated to it.
- A [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for the transaction pool. It found a lot of errors.

**As the team lead**

In these years we delivered the mainnet version of `fuel-core` (October 2024) and performed several major upgrades of the network. However, it was not due to my leadership skills. The team was simply good and was able to manage (almost) on its own. What it needed was coordinating and reviewing changes.

- Usually a feature or an idea started from a call, often with a drawing in Excalidraw. Then other people were investigating. Sometimes the start was just a branch with many changes inside, like for the [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) of the VM. A new transaction such as `Upload` later causes changes in the VM, then the core, the SDK and the compiler.
- GraphQL [forbids recursions](https://github.com/FuelLabs/fuel-core/pull/2330) now, and all its endpoints are calibrated by the measured speed of the node in each case.
- Discussing the roadmap with the CTO, sometimes the CEO. Usually they needed to hear how long a feature will take with the current number of people, and that's how we were deciding if we need to hire more. Interviews of all new candidates into the team were also a part of it.
- PagerDuty, together with the monitoring and DevOps teams. It was forks, high CPU usage, missed transactions, and strange behavior of the transaction pool and GraphQL.
- At some point, the team accepted the proposal to do refactoring of the whole `fuel-core`, and we started collaborative work on [it](https://github.com/FuelLabs/fuel-core/pull/839). A colleague suggested ports and adapters. We were sharing the screen and deciding what goes where. When one person was going to sleep, another one was driving.
- Contributed to the repos of other teams, mostly to bump `fuel-core`: Rust SDK and Sway. For the TypeScript SDK it was [WASM wrappers](https://github.com/FuelLabs/fuel-vm/pull/499) of `fuel-vm`, so they don't need to duplicate code.
- Nearly 1,000 reviewed PRs ([fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user), [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user)).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

The work is related to evolving the ecosystem and WASM smart contract development. Except for that, there were several projects of portfolio companies related to ink! and Substrate.
- Designed and implemented [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts) as the first library (analog of OpenZeppelin) to ease WASM smart contract development in the Polkadot community. It has over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- Features in ink! to improve the language syntax and simplify the development ([23 PRs](https://github.com/use-ink/ink/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx)), like the [storage](https://github.com/use-ink/ink/pull/1331). Also [decreased](https://github.com/use-ink/ink/pull/1174) the size of smart contracts.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_: the main idea of the project is decentralized storage (DFMS, in Golang) built on top of the blockchain (C++), with an execution layer for smart contracts. The job was plugins on the blockchain, a rework of the execution of DFMS to be parallel, and a simple [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) to write smart contracts with TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_: the first company with blockchain. The main project was the customization of the NEM blockchain, with new plugins, performance testing and optimizations (common transactions became 3× faster). Also wrote the first version of DFMS and much of the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk).

**Earlier** _(2015 – 2018)_: Junior Haxe/C++ Developer at [The Product Engine](https://www.productengine.com) (2016 – 2018), Junior C++/Qt Developer at [ODISW](http://sprut-ow.net) (2016) and Junior Swift/Objective-C Developer, freelance (2015 – 2016).

## 📖 Education
**Master's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2018 – 2020)_

**Bachelor's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2014 – 2018)_

## 🏆 Accomplishments

**Desktop Sharing Application** _(2019)_: [Desktop Sharing](https://github.com/xgreenx/desktop-sharing). It is like TeamViewer, but for local networks. Written with go-libp2p, cgo and FFmpeg.

**24th place, ACM ICPC SEERC 2017** (team [ONU_Luckomotive](https://icpc.global/regionals/finder/SEERC-2017/standings))

**Solved many programming olympiad problems** _(2016–2017)_ on [Timus](http://acm.timus.ru/author.aspx?id=189179), [Codeforces](http://codeforces.com/profile/xgreenx9999) and [E-olymp](https://www.e-olymp.com/ru/users/XGreenX99).

## 👤 About
I have an inquisitive mind and enjoy solving different problems. I like to come up with a solution to the problem,
implement it and watch how well it works :)

In my free time, I like to spend time with friends playing board games 🎲 and computer games 👾.
Like everything related to mathematics :)

I put "=)", ":)" or "=D" everywhere in my messages =D. Always in a good mood :)