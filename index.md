# Anatolii Osetsymskyi

_Rust engineer from Ukraine, living in Portugal (Lisbon area). Worked on the VM, the node client and the parallel execution of an Ethereum L2_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

Led the Rust client team at [Fuel](https://fuel.network), an Ethereum L2. We were 5 engineers on average and 8 at some point, and our work is the node [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and the [specification](https://github.com/FuelLabs/fuel-specs). Today the network does about 6 million transactions a day ([ETHBEAT, formerly L2BEAT](https://ethbeat.org/layer2s/projects/fuel)), and its bridge held [$318M](https://defillama.com/protocol/fuel-bridge) at its peak.

Nearly all of these transactions are orders of [o2](https://o2.app), an exchange with an order book. Almost its whole backend is my work of 2025–2026.

Started to work with blockchains in 2018 and became the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) of `fuel-core`.

I am looking for a role, remote or in Portugal, and prefer to write code and to prototype ideas, not to manage people.

## 🔧 Skills

- **Rust** is the language that I prefer the most. I enjoy its features, proc macros, trait system, async syntax, and memory management.
- **C/C++** is my first language from the university. I like its low-level stuff.
- **Golang** - goroutines are a fantastic feature for asynchronous code.
- **JavaScript/TypeScript** - every project that I worked on somehow required the usage of JS.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. Designed the initial protocol, did the infrastructure, and reviewed most of the stuff in the contracts and the indexer. We launched it in December 2026. Now my part is only some final technical decisions.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

Started as a Rust Core Blockchain Developer and was promoted to Team Lead of the client team after 9 months.

**As a developer**

Wrote almost the whole backend of [o2](https://o2.app) and its Rust client: 80% of its Rust code by `git blame` at the last commit. Outside traders did over $1.7B of volume there ([DefiLlama](https://defillama.com/dexs/o2-exchange)).

Also wrote the market-making bot of o2. It kept the spread between 0.15 and 5 bps and sent 20–30 transactions a second on average, about a third of all orders, and 100–150 at peak.

Before the improvements, o2 could do only 50 orders a second. At the end we achieved 400–500. For that we had a meeting with the compiler team and were discussing what we can improve. Made the VM faster, then another gain was our [gas costs](https://github.com/FuelLabs/chain-configuration/pull/65): an o2 order went from 962k to 491k gas. It is where removing the per-contract Merkle trees helped a lot (my design, implemented by the team). The compiler itself also gave a good gain. More orders per second allowed us to go from 4 markets to 10 or 11.

Designed the parallel executor and its scheduler, and made the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) and the skeleton from which the team continued. At the end, in free time, wrote a simulator and compared ten scheduling strategies in it, Block-STM and Calvin among them. Lanes won: on Fuel a transaction says in advance which contracts it uses, so the longest queue of one contract goes to one worker, and the rest is packed around it. Nothing is executed twice. On a load like o2 with 8 workers, lanes were about 6 times faster than sequential execution in the simulator, and Block-STM only 2 times, because it executes conflicting orders again. On a local node with 8 workers and 8 times the block gas limit, the [latest prototype](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx) held about 2,800 orders a second, with peaks above 3,200. The network also needs to sync these blocks via p2p, so validation should be about 3 times faster than the block time to be able to catch up. The blocks of such a run were validated in 0.23 seconds on average, against 0.94 with sequential execution. But we always had some changes in priorities, so it was not on mainnet when I left.

The forkless upgrades are my design and [implementation](https://github.com/FuelLabs/fuel-core/pull/1716). Before them, each testnet was just a new chain, because we had a lot of breaking changes. Once we had a more or less stable version, we introduced the upgrades and launched mainnet. Now it is one `Upgrade` transaction, and all nodes use the new state transition function. Mainnet went through 36 upgrades this way without a halt.

Overall there are many more things in the codebase. For example, syncing of 2 million blocks took 4 hours, and [now it is 20 minutes](https://github.com/FuelLabs/fuel-core/pull/1916). The other things are:
- The VM is about 30% faster after two or three rounds of my optimizations. In one of them the one big `match` became a [trait](https://github.com/FuelLabs/fuel-vm/pull/904) that is implemented per opcode. Other VMs have a vector of functions for it, but in our case the code is still readable.
- Designed the whole way how the fault proving games should work and what the roles are, and made the [initial prototype](https://github.com/FuelLabs/prover-poc) with our executor in SP1. In February 2025 the testnet was 1–2 months from running on fault proofs, but then the company shifted its focus.
- Compression for the DA layer was my design, with an example of how it can be done. Then the team [took it into work](https://github.com/FuelLabs/fuel-core/pull/1609). With it the network posts about 3 times fewer bytes than with gzip alone.
- Added [subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to pre-confirmations. A trade on o2 gets one in 16 ms at p50 and 90 ms at p99, from the client and back.
- [Pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313) in the client cut the wait for the status of a transaction from 70–100 ms to a few milliseconds.
- Designed the storage of the node. In [one of the PRs](https://github.com/FuelLabs/fuel-core/pull/1141) a row cache made object loads 2 times faster, and contract deserialization went from 53% to 10% of the profile.
- We did research and found that fewer reads of the storage and slots that store more than 32 bytes give a huge win. It is what we implemented as [dynamic storage](https://github.com/FuelLabs/fuel-vm/pull/982). Just the contracts of o2 were not migrated to it.
- Wrote a [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for the transaction pool, which found a lot of errors.

**As the team lead**

In these years we delivered the mainnet version of `fuel-core` (October 2024) and performed several major upgrades of the network. It was easy to ship, because the team was good and was able to manage (almost) on its own. I was coordinating and reviewing changes.

- Usually a feature or an idea started from my explanation on a call, often in Excalidraw. Then other people were investigating. Sometimes it started from my branch with many changes inside, like for the [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) of the VM.
- Forbade [recursions](https://github.com/FuelLabs/fuel-core/pull/2330) in GraphQL, calibrated all endpoints and measured the speed of the node in each case.
- Discussed the roadmap with the CTO, sometimes the CEO. Usually my part was to propose technical solutions, what can be done and what can't, and to say how long a feature will take with the current number of people. Based on that we were deciding what to implement and if we need to hire more. Also interviewed all new candidates into the team.
- Was on PagerDuty together with the monitoring and DevOps teams. It was forks, high CPU usage, missed transactions, and strange behavior of the transaction pool and GraphQL.
- At some point, the team accepted my proposal to do refactoring of the whole `fuel-core`, and we started collaborative work on [it](https://github.com/FuelLabs/fuel-core/pull/839). A colleague suggested ports and adapters. We were sharing the screen and deciding what goes where. When one person was going to sleep, another one was driving.
- Contributed to the repos of other teams, mostly to bump `fuel-core`: Rust SDK and Sway. For the TypeScript SDK made [WASM wrappers](https://github.com/FuelLabs/fuel-vm/pull/499) of `fuel-vm`, so they don't need to duplicate code.
- Reviewed nearly 1,000 PRs ([fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user), [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user)).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

The work is related to evolving the ecosystem and WASM smart contract development. Except for that, there were several projects of portfolio companies related to ink! and Substrate.
- Designed and implemented [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts) as the first library (analog of OpenZeppelin) to ease WASM smart contract development in the Polkadot community. It has over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- In ink! worked on features to improve the language syntax and simplify the development ([23 PRs](https://github.com/use-ink/ink/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx)), like the [storage](https://github.com/use-ink/ink/pull/1331). Also [decreased](https://github.com/use-ink/ink/pull/1174) the size of smart contracts.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_: the main idea of the project is decentralized storage (DFMS, in Golang) built on top of the blockchain (C++), with an execution layer for smart contracts. Implemented plugins on the blockchain, reworked the execution of DFMS to be parallel, and made a simple [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) to write smart contracts with TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_: it was my first company with blockchain. The main project was the customization of the NEM blockchain, with new plugins, performance testing and optimizations (common transactions became 3× faster). Also wrote the first version of DFMS and much of the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk).

**Earlier** _(2015 – 2018)_: Junior Haxe/C++ Developer at [The Product Engine](https://www.productengine.com) (2016 – 2018), Junior C++/Qt Developer at [ODISW](http://sprut-ow.net) (2016) and Junior Swift/Objective-C Developer, freelance (2015 – 2016).

## 📖 Education
**Master's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2018 – 2020)_

**Bachelor's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2014 – 2018)_

## 🏆 Accomplishments

**Desktop Sharing Application** _(2019)_: [Desktop Sharing](https://github.com/xgreenx/desktop-sharing) is like TeamViewer, but for local networks. It is written with go-libp2p, cgo and FFmpeg.

**24th place, ACM ICPC SEERC 2017** (team [ONU_Luckomotive](https://icpc.global/regionals/finder/SEERC-2017/standings))

**Solved many programming olympiad problems** _(2016–2017)_ on [Timus](http://acm.timus.ru/author.aspx?id=189179), [Codeforces](http://codeforces.com/profile/xgreenx9999) and [E-olymp](https://www.e-olymp.com/ru/users/XGreenX99).

## 👤 About
I have an inquisitive mind and enjoy solving different problems. I like to come up with a solution to the problem,
implement it and watch how well it works :)

In my free time, I like to spend time with friends playing board games 🎲 and computer games 👾.
Also like everything related to mathematics :)

I put "=)", ":)" or "=D" everywhere in my messages =D. Always in a good mood :)