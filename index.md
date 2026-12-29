# Anatolii Osetsymskyi

_Rust engineer from Ukraine, living in Portugal (Lisbon area). Wrote a big part of an Ethereum L2: its node, its VM and the main exchange on it_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

Led the Rust client team at [Fuel](https://fuel.network), an Ethereum L2: 5 engineers on average and 8 at some point. Our work is the node [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and the [specification](https://github.com/FuelLabs/fuel-specs). Became the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) of `fuel-core`. The bridge of the network held [$318M](https://defillama.com/protocol/fuel-bridge) at its peak, and today the network does about 6 million transactions a day ([ETHBEAT, formerly L2BEAT](https://ethbeat.org/layer2s/projects/fuel)).

In short:

- Designed and implemented the forkless upgrades. Mainnet went through 36 of them without a halt.
- Wrote almost the whole backend of [o2](https://o2.app), an exchange where each order is executed by a smart contract on the blockchain. Outside traders did over $1.7B of volume there.
- Together with the compiler team made the chain fast enough for it: from 50 to 400–500 orders a second, where each order goes through the p2p network, the VM and the storage. A trade gets its result in 16 ms at p50 and 90 ms at p99, from the client to the block producer and back.
- Designed the parallel execution and wrote its first prototype. On a local node with 8 workers and 8 times the block gas limit, a block is validated in 0.23 seconds, against 0.94 with sequential execution. In the simulator it is about 6 times faster than sequential execution on a load like o2, and Block-STM only 2 times.
- Designed the fault proving and wrote its first prototype, which proves a block from a real node in SP1.

I am looking for a principal engineer role, remote or in Portugal. I prefer to design, prototype, optimize and write code, not to manage people. Work with blockchains since 2018.

## 💼 Work experience

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

Started as a Rust Core Blockchain Developer and was promoted to Team Lead of the client team after 9 months.

### Upgrades without a fork

- **Problem:** we had a lot of breaking changes, so each testnet was just a new chain. For mainnet it was not possible.
- **What I did:** [designed](https://github.com/FuelLabs/fuel-core/issues/1511) and [implemented](https://github.com/FuelLabs/fuel-core/pull/1716) the forkless upgrades. The state transition is compiled to WASM and is stored on the chain, so one [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707) moves all nodes to the new version.
- **Result:** [36 upgrades of mainnet](https://github.com/FuelLabs/chain-configuration/tree/master/upgradelog/ignition) without a halt: 25 of the state transition and 11 of the consensus parameters.

### o2, an exchange on the blockchain

- **Problem:** usually an exchange matches orders in the memory of one server. In o2 each order is a transaction that goes through the p2p network, the VM and the storage.
- **What I did:** wrote almost the whole backend and its Rust client, 80% of the Rust code by `git blame` at the last commit. It simulates the order book and streams events to the traders. To read the chain it uses the general [Rust indexer](https://github.com/FuelLabs/fuel-rust-indexer) that I wrote for Fuel. The indexer streams events already from pre-confirmations, before the block is made, and handles rollbacks. Also wrote the market-making bot, which was made to give traders a low spread: between 0.15 and 5 bps, with 100–150 transactions a second at peak.
- **Result:** outside traders did over $1.7B of volume ([DefiLlama](https://defillama.com/dexs/o2-exchange)).

### 8–10 times more orders a second

- **Problem:** o2 could do only 50 orders a second.
- **What I did:** the VM is about 30% faster after my optimizations. In one of them I turned the one big `match` into a [trait](https://github.com/FuelLabs/fuel-vm/commit/54c60e77890c25812a97ed614aaaedfdf703f6f4) that is implemented per opcode, and many others I gave to a colleague as a [branch](https://github.com/FuelLabs/fuel-vm/commit/1da2f7f3c778c4b501888e8b56e5b33e370374f4). Designed how to [remove](https://github.com/FuelLabs/fuel-core/issues/2042) the per-contract Merkle trees (implemented by the team), and it made the storage cheaper. With the new gas costs an o2 order went from 962k to 491k gas. The compiler team gave the rest.
- **Result:** 400–500 orders a second, so o2 went from 4 markets to 10 or 11.

### Result of a trade in 16 ms

- **Problem:** Fuel makes a block once a second, and for trading it is too slow.
- **What I did:** added [subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to pre-confirmations. The block producer sends the result via p2p right after it executes the transaction.
- **Result:** 16 ms at p50 and 90 ms at p99, the whole way from the client, through the o2 server and a sentry node, to the block producer and back.

### Parallel execution

- **Problem:** many orders of o2 touch the same contract, so they conflict when they are executed in parallel.
- **What I did:** designed the executor and its scheduler, and made the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) and the skeleton from which the team continued. On Fuel a transaction says in advance which contracts it uses. So the longest queue of one contract goes to one worker, and the rest is packed around it. Compared ten strategies in a simulator, Block-STM and Calvin among them. On a load like o2 with 8 workers this one was about 6 times faster than sequential execution, and Block-STM only 2 times, because it executes conflicting orders again.
- **Result:** on a local node with 8 workers and 8 times the block gas limit, the [latest prototype](https://github.com/FuelLabs/fuel-core/commit/8c27685ee77b2848d3f800cd229515a68095cbeb) held about 2,800 orders a second, with peaks above 3,200. [Validation](https://github.com/FuelLabs/fuel-core/commit/32031b26a08fade7a88055e3a2a34460c7c5952c) of its blocks took 0.23 seconds on average, against 0.94 with sequential execution. The company changed its priorities, so it was not on mainnet when I left.

### Fault proving

- **What I did:** designed how the fault proving games should work, what the roles are and what the ZK proofs cover. Compression of the blocks needed its own game, and we designed it together. Made the executor of the node [`no_std`](https://github.com/FuelLabs/fuel-core/pull/2040) and wrote the [first prototype](https://github.com/FuelLabs/prover-poc/blob/8479e26da60ccfb0b94a66eedb97387844b5fd81/sp1/prover/src/lib.rs#L110), which runs it in SP1 on a block from a real node.
- **Result:** a proof of a block took about an hour on my machine without a GPU, and about half a minute in the SP1 network. In February 2025 the testnet was 1–2 months from running on fault proofs. Then the company shifted its focus.

### Storage, sync and data

- Syncing of 2 million blocks took 4 hours, and [now it is 20 minutes](https://github.com/FuelLabs/fuel-core/pull/1916), because the next blocks are fetched while the current ones execute.
- Designed the storage of the node. In [one of the PRs](https://github.com/FuelLabs/fuel-core/pull/1141) a row cache made object loads 2 times faster, and contract deserialization went from 53% to 10% of the profile.
- Designed the compression for the DA layer, with an [example](https://github.com/FuelLabs/fuel-vm/commit/54a3d65e1f9d7ec655dc1e51b3f82370eb807af2) of how it can be done, and the team took it into work. The network posts about 3 times fewer bytes than with gzip alone.
- After our [research](https://github.com/FuelLabs/fuel-specs/issues/517) we implemented [dynamic storage](https://github.com/FuelLabs/fuel-vm/pull/982): fewer reads and slots that store more than 32 bytes. Just the contracts of o2 were not migrated to it.

### Leading the team

My design decisions in the [specification](https://github.com/FuelLabs/fuel-specs/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx), like new opcodes and the `Upgrade` transaction, later caused changes in the VM, the node, the SDKs and the compiler. So I was working with all these teams.

In these years we delivered the mainnet version of `fuel-core` (October 2024) and several major upgrades of the network. We did it all together: I was leading the team, writing features myself and working side by side with my coworkers.

- Usually a feature started from my explanation on a call, often in Excalidraw, or from my branch with many changes inside, like for the [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) of the VM.
- Discussed the roadmap with the CTO, sometimes the CEO: proposed technical solutions and said how long a feature will take. Interviewed all new candidates into the team.
- Was on PagerDuty: forks, high CPU usage, missed transactions.
- I proposed to refactor the whole `fuel-core`. A colleague came up with the [architecture](https://github.com/FuelLabs/fuel-core/pull/663), and then we all did the change together on a shared screen. The first step was my [split of the main types](https://github.com/FuelLabs/fuel-core/pull/838).
- Reviewed nearly 1,000 PRs ([fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user), [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user)).

**Own project** _(September 2026 – now)_: co-founder of [handles.link](https://handles.link). It turns the handle that you already have on X, Google, GitHub or Telegram into a payment address, so you send crypto to a name and not to `0x71c…394E`.

- You can pay a person who has no wallet yet. The money waits in a smart contract until they link their handle, and we never hold it.
- The owner proves the account with a zero-knowledge proof that is made right in the browser. No new name, no app and no seed phrase.
- It works on 10 networks, Ethereum, Base and Arbitrum among them, and through ENS a handle also works in wallets that never heard about us.

We launched it in December 2026. I designed the initial protocol, do the infrastructure and review most of the contracts and the indexer. Now I work on it full time and build the next product on top of it.

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

- Designed and implemented [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts) as the first library (analog of OpenZeppelin) to ease WASM smart contract development in the Polkadot community. It has over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- In ink! worked on features to improve the language syntax and simplify the development ([23 PRs](https://github.com/use-ink/ink/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx)), like the [storage](https://github.com/use-ink/ink/pull/1331). Also [decreased](https://github.com/use-ink/ink/pull/1174) the size of smart contracts.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.siriuschain.io) _(April 2020 – April 2021)_: the main idea of the project is decentralized storage (DFMS, in Golang) built on top of the blockchain (C++), with an execution layer for smart contracts. Implemented plugins on the blockchain, reworked the execution of DFMS to be parallel, and made a simple [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) to write smart contracts with TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_: it was my first company with blockchain. The main project was the customization of the NEM blockchain, with new plugins, performance testing and optimizations (common transactions became 3× faster). Also wrote the first version of DFMS and much of the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk).

**Earlier** _(2015 – 2018)_: Junior Haxe/C++ Developer at [The Product Engine](https://www.productengine.com) (2016 – 2018), Junior C++/Qt Developer at [ODISW](http://sprut-ow.net) (2016) and Junior Swift/Objective-C Developer, freelance (2015 – 2016).

## 🔧 Skills

- **Rust** is the language that I prefer the most, and since 2021 my main one: the VM, the node, the exchange and ink! are all in it. I enjoy its proc macros, trait system, async syntax, and memory management.
- **C/C++** is my first language from the university. Wrote blockchain plugins in it for NEM and ProximaX.
- **Golang** - wrote an SDK and a decentralized storage in it.
- **JavaScript/TypeScript** - every project that I worked on somehow required the usage of JS.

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
