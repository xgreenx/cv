# Anatolii Osetsymskyi

_Rust core engineer who worked on an Ethereum L2's node client, VM and parallel execution. Also C++ and Go. From Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

I was the team lead of the Rust client team at [Fuel](https://fuel.network), an Ethereum L2. We were 5 engineers on average and 8 at some point, and our work is the node [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and the [specification](https://github.com/FuelLabs/fuel-specs). Today the network does about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)).

Nearly all of them are orders of [o2](https://o2.app), an exchange with an order book. I built its backend in 2025–2026.

I started to work with blockchains in 2018. In `fuel-core` I'm the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors).

Now I'm looking for a role, remote or in Portugal. I prefer not to manage people. I like to write code and to prototype ideas.

## 🔧 Skills

- **Rust** is the language that I prefer the most. I enjoy its features, proc macros, trait system, async syntax, and memory management.
- **C/C++** - my first language from the university. I like its low-level stuff.
- **Golang** - I prefer it for asynchronous code, because goroutines are a fantastic feature.
- **JavaScript/TypeScript** - every project that I worked on somehow required the usage of JS.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. I designed the initial protocol, did the infrastructure, and reviewed most of the stuff in the contracts and the indexer. We launched it in December 2026. Now I only do some final technical decisions.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

I started as a Rust Core Blockchain Developer and was promoted to Team Lead of the client team after 9 months.

**As a developer**

In [o2](https://o2.app) I implemented almost the whole backend and the Rust client. Outside traders did over $1.7B of volume there ([DefiLlama](https://defillama.com/dexs/o2-exchange)). I also wrote a bot that was maintaining a low spread, 20–30 transactions a second on average, so as not to spam the chain. Before we started the improvements, o2 could do only 50 orders a second. When I was leaving, we achieved 400–500. For that we had a meeting with the compiler team and were discussing what we can improve. I improved the VM, then another gain was our [gas costs](https://github.com/FuelLabs/chain-configuration/pull/65). It is where removing the Merkle trees helped a lot (my design, [implemented](https://github.com/FuelLabs/fuel-core/pull/3099) by the team). The compiler itself also gave a good gain. More orders per second allowed us to move from 4 markets to 10 or 11.

The parallel executor and its scheduler were designed by me too. I made the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) and the [skeleton](https://github.com/FuelLabs/fuel-core/compare/master...feature/paralel-executor-test) from which the team continued. The scheduler I was doing at the end, in my free time. I compared many algorithms in different scenarios, and the [one that I took](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx) did 1,670 orders a second on my local node, against 840 with the existing one. But we always had some changes in priorities, and I was assigned to other stuff. So it was not on mainnet when I left.

Forkless upgrades: I designed ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)) and implemented them. Before that, we just started a new chain for each testnet, because we had a lot of breaking changes. Once we had a more or less stable version, we introduced the upgrades and launched mainnet. Now it is one [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707), and all [nodes](https://github.com/FuelLabs/fuel-core/pull/1716) use the new state transition function.

Overall there are a lot of things that I touched in the codebase:
- The VM is about 30% faster. I had two or three rounds of that. In one of them I changed the one big `match` into a [trait](https://github.com/FuelLabs/fuel-vm/pull/904) that is implemented per opcode. Other VMs have a vector of functions for it, but in our case the code is still readable.
- A branch with [micro-optimizations](https://github.com/FuelLabs/fuel-vm/pull/986/commits/1da2f7f3c778c4b501888e8b56e5b33e370374f4) of the VM, from which the team took the useful changes one by one ([994](https://github.com/FuelLabs/fuel-vm/pull/994), [995](https://github.com/FuelLabs/fuel-vm/pull/995)).
- Syncing of 2 million blocks took 4 hours, and [now it is 20 minutes](https://github.com/FuelLabs/fuel-core/pull/1916).
- [Subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to pre-confirmations. In o2 a trader gets one in 16 ms (p50), and it goes through the network of nodes, not one server.
- [Pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313) in the client.
- Storage of the node: [typed tables](https://github.com/FuelLabs/fuel-core/pull/1576), [separate databases](https://github.com/FuelLabs/fuel-core/pull/1629), [execution of blocks in the past](https://github.com/FuelLabs/fuel-core/pull/1996).
- Proposed [cold and hot storage charges](https://github.com/FuelLabs/fuel-vm/issues/983) and [slots that store more than 32 bytes](https://github.com/FuelLabs/fuel-specs/issues/517).
- Fault proving. I designed the whole way how the games should work and what the roles are, and made the [initial prototype](https://github.com/FuelLabs/prover-poc) with our [executor](https://github.com/FuelLabs/fuel-core/pull/2040) in SP1.
- Compression for the DA layer. I designed it and implemented an example of how it can be done, before the team [took it into work](https://github.com/FuelLabs/fuel-core/pull/1609).
- A [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for the transaction pool. It found a lot of errors.
- Retryable messages of the Ethereum bridge ([VM](https://github.com/FuelLabs/fuel-vm/pull/373), [node](https://github.com/FuelLabs/fuel-core/pull/1067)).

**As the team lead**

While I was a team lead, we delivered the mainnet version of `fuel-core` (October 2024) and performed several major upgrades of the network, including ZK opcodes, reworking the transaction pool, and pre-confirmations. However, it was not due to my leadership skills. The team was simply good and was able to manage (almost) on its own. I was coordinating and reviewing changes.

- Usually we had calls on which I was describing a feature or an idea, often in Excalidraw. Then other people were investigating. Sometimes I just created a branch with many changes inside and gave it to the team, to extract them one by one, like the [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) of the VM and the [state roots](https://github.com/FuelLabs/fuel-core/pull/2553#issuecomment-2595104323).
- Designed new opcodes and transactions, for example [`Upload`](https://github.com/FuelLabs/fuel-specs/pull/570). Such a decision later causes changes in the VM, then the core, the SDK and the compiler.
- In GraphQL I [forbade recursions](https://github.com/FuelLabs/fuel-core/pull/2330) and calibrated all endpoints. I measured the speed of the node in each case.
- The CTO, sometimes the CEO, and I were discussing the roadmap. Usually I was coming and saying how long a feature will take with the current number of people, and that's how we were deciding if we need to hire more.
- Interviewed all new candidates into my team. Not to say I enjoy this, but I can quickly understand if a candidate fits a technical role.
- PagerDuty, together with the monitoring and DevOps teams. It was forks, high CPU usage, missed transactions, and strange behavior of the transaction pool and GraphQL.
- At some point, my proposal to do refactoring of the whole `fuel-core` was accepted, and we started collaborative work on [it](https://github.com/FuelLabs/fuel-core/pull/839). A colleague suggested [ports and adapters](https://github.com/FuelLabs/fuel-core/pull/663). We were sharing the screen and deciding what goes where. When one person was going to sleep, another one was driving.
- Contributed to the repos of other teams, mostly to bump `fuel-core`: [Rust SDK](https://github.com/FuelLabs/fuels-rs/commits?author=xgreenx), [Sway](https://github.com/FuelLabs/sway/commits?author=xgreenx), [data systems](https://github.com/FuelLabs/data-systems/commits?author=xgreenx).
- Did [WASM wrappers](https://github.com/FuelLabs/fuel-vm/pull/499) of `fuel-vm` for the TypeScript SDK team, so they don't need to duplicate code.
- Reviewed nearly 1,000 PRs ([fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user), [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user)). In some I implemented the basic part myself, and the author continued: [balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [coins to spend](https://github.com/FuelLabs/fuel-core/pull/2529), [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

The work is related to evolving the ecosystem and WASM smart contract development. Except for that, I worked on several projects of portfolio companies related to ink! and Substrate.
- Designed and implemented [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts) as the first library (analog of OpenZeppelin) to ease WASM smart contract development in the Polkadot community. It has over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- Designed and implemented features in ink! to improve the language syntax and simplify the development ([23 PRs](https://github.com/use-ink/ink/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx)), like the [storage](https://github.com/use-ink/ink/pull/1331). Also [decreased](https://github.com/use-ink/ink/pull/1174) the size of smart contracts.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_: the main idea of the project is decentralized storage (DFMS, in Golang) built on top of the blockchain (C++), with an execution layer for smart contracts. I implemented plugins on the blockchain, reworked the execution of DFMS to be parallel, and made a simple [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) to write smart contracts with TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_: it was a company where I started work with blockchain. The main project was the customization of the NEM blockchain, with new plugins, performance testing and optimizations (common transactions became 3× faster). Also wrote the first version of DFMS and much of the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk).

**Earlier** _(2015 – 2018)_: Junior Haxe/C++ Developer at [The Product Engine](https://www.productengine.com) (2016 – 2018), Junior C++/Qt Developer at [ODISW](http://sprut-ow.net) (2016) and Junior Swift/Objective-C Developer, freelance (2015 – 2016).

## 📖 Education
**Master's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2018 – 2020)_

**Bachelor's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2014 – 2018)_

## 🏆 Accomplishments

**Desktop Sharing Application** _(2019)_: [Desktop Sharing](https://github.com/xgreenx/desktop-sharing), a TeamViewer for local networks on go-libp2p, cgo and FFmpeg.

**24th place, ACM ICPC SEERC 2017** (team [ONU_Luckomotive](https://icpc.global/regionals/finder/SEERC-2017/standings))

**Solved many programming olympiad problems** _(2016–2017)_ on [Timus](http://acm.timus.ru/author.aspx?id=189179), [Codeforces](http://codeforces.com/profile/xgreenx9999) and [E-olymp](https://www.e-olymp.com/ru/users/XGreenX99).

## 👤 About
I have an inquisitive mind and enjoy solving different problems. I like to come up with a solution to the problem,
implement it and watch how well it works :)

In my free time, I like to spend time with friends playing board games 🎲 and computer games 👾.
Like everything related to mathematics :)

I put "=)", ":)" or "=D" everywhere in my messages =D. Always in a good mood :)