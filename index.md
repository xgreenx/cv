# Anatolii Osetsymskyi

_Rust core team lead, blockchain. Rust/C++/Go developer, living in Portugal. A resident of Ukraine_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

Rust core team lead at [Fuel](https://fuel.network): I lead its client team of 5–8 engineers; the team builds `fuel-core`, the FuelVM and its specification, which run the Fuel mainnet, live since October 2024.
In blockchain since 2018; at Fuel since 2022, leading its client team since 2023 and on call for its live networks.
In 2025-2026, I built the backend of [o2](https://o2.app), the order-book exchange on Fuel, with over $1.7B traded ([DefiLlama](https://defillama.com/dexs/o2-exchange)).

## 🔧 Skills

- **Rust** (main): the language I prefer the most, for its trait system, proc macros, async syntax and memory management.
- **C/C++**, **Go**, **TypeScript/JavaScript**.

## 💼 Work experience

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 - Present)_

I joined as a Rust Core Blockchain Developer and was promoted to Team Lead of the Client team after 9 months.
Fuel is a modular execution layer with its own virtual machine, the FuelVM, which runs Sway bytecode.

As the team lead, I:
- Led the team that owns the [FuelVM specification](https://github.com/FuelLabs/fuel-specs), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and [fuel-core](https://github.com/FuelLabs/fuel-core), the node of the Fuel chain.
- Shipped with the team the mainnet `fuel-core` with upgradability and good attack resilience, then upgrades with ZK opcodes, a faster FuelVM, and a reworked transaction pool and block production that emit pre-confirmations.
- Proposed [refactoring the whole `fuel-core`](https://github.com/FuelLabs/fuel-core/pull/839); the team did it together over several days and got a clear project structure.
- Was part of the monitoring and DevOps teams and on PagerDuty for the live networks: I fixed forks, high CPU use and missed transactions, and investigated user reports and odd behaviour of the transaction pool and the GraphQL API.
- Spent most of my time leading the team once it reached 8 engineers: running its board and issues, 1:1s and retros, and reviewing nearly a thousand of my colleagues' PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user).
- Reviewed with code where it helped: in 30+ PRs to colleagues' branches I wrote the base of a change, which the author then applied to the rest, for example [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419), [the balances index](https://github.com/FuelLabs/fuel-core/pull/2465) and [the coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529).

As a developer, I:
- Made the node faster: [parallel block sync](https://github.com/FuelLabs/fuel-core/pull/1916) takes 20 minutes for 2M blocks instead of 4 hours; I also made [database reads](https://github.com/FuelLabs/fuel-core/pull/1141) and [the contract state root](https://github.com/FuelLabs/fuel-vm/pull/484) faster.
- [Implemented forkless upgrades](https://github.com/FuelLabs/fuel-core/pull/1716) of the chain through an on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707), with [compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) between old and new node versions.
- Built the first prototype of Fuel's fault proving ([prover-poc](https://github.com/FuelLabs/prover-poc)): the unmodified `fuel-core` executor, [made `no_std`](https://github.com/FuelLabs/fuel-core/pull/2040), validates a real block inside the SP1 zkVM; the team built its RISC Zero and SP1 prototypes on it.
- Designed the [compression of blocks for the DA layer](https://github.com/FuelLabs/fuel-core/issues/1623) and built a first example before the team implemented it; later [split it into compression, decompression and registry](https://github.com/FuelLabs/fuel-core/pull/2257).
- Designed the node's storage: [a separate database per data domain](https://github.com/FuelLabs/fuel-core/pull/1629) and [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) to re-execute past blocks.
- Reworked block production and fees: [blocks filled by the used gas](https://github.com/FuelLabs/fuel-core/pull/1220), [account-based fee collection](https://github.com/FuelLabs/fuel-core/pull/1407) and [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074).
- Wrote the fuzzer and the in-pool dependency checks of [TxPool v2](https://github.com/FuelLabs/fuel-core/pull/2162).
- In 2025-2026, built the backend of [o2](https://o2.app), the exchange with on-chain order books on Fuel; it syncs chain events at ~1.2k blocks per second, and for it `fuel-core` got [one stream of new and old blocks](https://github.com/FuelLabs/fuel-core/pull/3166) and [read storage split from write storage](https://github.com/FuelLabs/fuel-core/pull/3164).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 - August 2022)_

Ecosystem work and WASM smart contract development on Polkadot (ink! and Substrate), including projects for portfolio companies.
- Designed and built [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts), the first library of standard WASM contracts in the Polkadot community (an analog of OpenZeppelin).
- Designed ([event](https://github.com/paritytech/ink/pull/1243) refactoring) and implemented ([storage](https://github.com/paritytech/ink/issues/1134), [dispatching](https://github.com/paritytech/ink/pull/1017)) major features of ink! to simplify its syntax.
- Designed and implemented the [Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-22.md), [Non-Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-34.md) and [Multi token](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-35.md) standards for WASM smart contracts.
- Ported two large projects (30+ contracts) from Solidity to ink!, and made the Graph indexer for PancakeSwap 25x faster, to keep up with BNB Smart Chain.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 - April 2021)_

Decentralized storage (DFMS, in Go) on a blockchain (C++) with WASM smart contracts (Rust, AssemblyScript).
- Reworked the DFMS execution layer: parallel execution through a new event system, locks on only the data an execution touches, and a consensus of executors for non-deterministic operations such as HTTP requests.
- Designed a new, more secure storage flow for users and storage providers, with the blockchain plugins for it (analogs of Cosmos modules, in C++).
- Made the unconfirmed-transaction cache 2x faster, and wrote the [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) for smart contracts in TypeScript.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 - April 2020)_

Where I started in blockchain: customizing the NEM blockchain with new features, plugins and optimizations, and integrating it with IoT.
- Built a performance-testing framework with metrics for the blockchain; with it, made common transactions 3x and custom transactions 1.5x faster.
- Designed and built the first version of the DFMS, integrated with the blockchain through new plugins; refactored its [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk) to match.
- Wrote a C++ SDK and examples for IoT devices to interact with the NEM and ProximaX blockchains.

**Earlier** _(2015 - 2018)_
- **Junior Haxe/C++ Developer**, [The Product Engine](https://www.productengine.com) _(2016 - 2018)_: a new UI for DVRs; halved the app's memory use by removing leaks in image loading and caching.
- **Junior C++/Qt Developer**, [ODISW](http://sprut-ow.net) _(2016)_: city lighting management for several cities in Ukraine, with a new remote terminal for its electric control system.
- **Junior Swift/Objective-C Developer**, freelance _(2015 - 2016)_: an iOS app managing surveillance cameras via FFmpeg.

## 📖  Education
**Master's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2018 - 2020)_

**Bachelor's in Applied Mathematics**, [Odesa I. I. Mechnikov National University](http://onu.edu.ua/en/) _(2014 - 2018)_

## 🏆 Accomplishments

**Desktop Sharing Application** _(2019)_ <br>
Developed an analog of TeamViewer for local usage called [Desktop Sharing](https://github.com/xgreenx/desktop-sharing)
via go-libp2p, c-go, and FFmpeg.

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