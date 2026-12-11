# Anatolii Osetsymskyi

_Rust core team lead, blockchain. Rust/C++/Go developer, living in Amsterdam, Netherlands. A resident of Ukraine_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

## 🔧 Skills

- **Rust** (main): the language I prefer the most, for its trait system, proc macros, async syntax and memory management.
- **C/C++**, **Go**, **TypeScript/JavaScript**.

## 💼 Work experience

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 - Present)_

I joined as a Rust Core Blockchain Developer and was promoted to Team Lead of the Client team after 9 months.
Fuel is a modular execution layer with its own virtual machine, the FuelVM, which runs Sway bytecode.

My team owns the [FuelVM specification](https://github.com/FuelLabs/fuel-specs), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and [fuel-core](https://github.com/FuelLabs/fuel-core), the node of the Fuel chain.
While I led the team, we delivered the mainnet `fuel-core` with upgradability and good attack resilience, then upgrades with ZK opcodes, a faster FuelVM, and a reworked transaction pool and block production that emit pre-confirmations.
I coordinated the work and reviewed nearly a thousand of my colleagues' PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user).

On big features I also wrote code: for [TxPool v2](https://github.com/FuelLabs/fuel-core/pull/2162) I wrote a fuzzer over random graphs of dependent transactions, and moved the dependency checks into the pool, rejecting diamond dependencies to keep it simple.

As a developer, I:
- Made the node faster: [parallel block sync](https://github.com/FuelLabs/fuel-core/pull/1916) takes 20 minutes for 2M blocks instead of 4 hours; I also made [database reads](https://github.com/FuelLabs/fuel-core/pull/1141) and [the contract state root](https://github.com/FuelLabs/fuel-vm/pull/484) faster.
- [Implemented forkless upgrades](https://github.com/FuelLabs/fuel-core/pull/1716) of the chain through an on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707), with [compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) between old and new node versions.
- Designed the node's storage: [a separate database per data domain](https://github.com/FuelLabs/fuel-core/pull/1629) and [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) to re-execute past blocks.
- Reworked block production and fees: [blocks filled by the used gas](https://github.com/FuelLabs/fuel-core/pull/1220), [account-based fee collection](https://github.com/FuelLabs/fuel-core/pull/1407) and [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074).
- In 2025-2026, built the backend of [o2](https://o2.app), the exchange with on-chain order books on Fuel, syncing chain events at ~1.2k blocks per second; for it, `fuel-core` got [one stream of new and old blocks](https://github.com/FuelLabs/fuel-core/pull/3166) and [read storage split from write storage](https://github.com/FuelLabs/fuel-core/pull/3164).
- Proposed [refactoring the whole `fuel-core`](https://github.com/FuelLabs/fuel-core/pull/839); the team did it together over several days and got a clear project structure.

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 - August 2022)_

The work is related to evolving the ecosystem and WASM smart contract development. Except for that,
I worked on several projects for portfolio companies related to ink! and substrate development.
- Successfully ported two big projects from Solidity to ink! (30+ contracts) that increased the coverage of the audience.
- Designed and implemented [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts) as a first library (analog of OpenZeppelin) to ease out WASM smart contract development experience in the Polkadot community.
- Implemented functionality for upgradeable contracts on all execution layers.
- Designed ([event](https://github.com/paritytech/ink/pull/1243) refactoring) and implemented ([storage](https://github.com/paritytech/ink/issues/1134), [dispatching](https://github.com/paritytech/ink/pull/1017)) major features in the ink! to improve the language syntax and simplify the development.
- Designed the architecture of substrate-based blockchain with inner yield protocols.
- Decreased the size of smart contracts (10-15%) to improve on-chain performance.
- Designed and implemented standards of [Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-22.md), [Non-Fungible](https://github.com/w3f/PSPs/blob/master/PSPs/psp-34.md), and [Multi tokens](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-35.md) to unify the interface for the WASM smart contract ecosystem.
- Optimized (x25) the Graph indexer for PancakeSwap to process transactions with the speed of the binance smart chain.
- Technical interviewer for a dozen candidates. Not to say I enjoy this, but I can quickly understand if a candidate fits a technical role.

**GO/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 - April 2021)_

The main idea of the project is decentralized storage (DFMS written on Golang) built on top of
the blockchain (C++) with an execution layer for smart contracts (WASM Rust/TS Assemblyscript).
- Designed (for the blockchain and DFMS) a new, more secure version of the storage with an improved flow for users and storage providers.
- Implemented main plugins (analogs of Cosmos Modules but on C++) of new business logic on the blockchain.
- Refactored the logic of the Merkle tree calculation and optimized (x2) the work of the unconfirmed cache.
- Refactored the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk) to be compatible with a new blockchain version.
- Fully reworked the execution level of the DFMS:
  - Implemented a new system of events to parallelize the execution and fix previous bugs related to conflicting executions.
  - Changed the storage's workflow to lock only data cells related to execution instead of the whole storage.
  - Added support for new host's functions and integrated them into the VM to increase the functionality.
  - Designed and implemented the consensus of executors for non-deterministic operations (e.g. HTTP requests)
- Implemented simple [TS Assemblyscript](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) to write smart contracts with TypeScript and compile them into WASM to run on executors.
- Refactored IPFS Merkle DAG module of the file system to be compatible with blockchain structure.
- Debugging and fixing bugs on the blockchain side related to
  - inconsistent state due to incorrect state reverts
  - corrupted pointers
  - vulnerabilities related to DDoS
  - invalid transaction propagation

**C++/GO Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 - April 2020)_

It was a company where I started work with blockchain.
The main project was the customization and updating of the NEM blockchain,
adding new features, new plugins, performance testing, and optimizations.
Side projects were related to the integration of the blockchain with IoT.
- Added metrics into the code and created a framework for performance testing of the blockchain.
  Based on the results of the testing:
  - Optimized the processing of common transactions(x3) and custom transactions(x1.5).
  - Found and fixed several bugs with race conditions and reported them to the NEM team.
  - Found vulnerability with DDoS protection against invalid transactions that we fixed by changing the token economic model.
  - Those metrics and that framework were used during network upgrades to find and fix regressions.
- Designed and developed the first version of DFMS and integrated it with the blockchain. Integration includes:
  - Implement new plugins on the blockchain to support storage manipulations and charge tokens for storage usage.
  - Actualization and refactoring of the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk) for interactions with blockchain.
  - Integration of new SDK and business logic into DFMS and CLI.
  - All changes include the unit and e2e testing.
- Developed a C++ SDK to interact with NEM/ProximaX blockchain from IoT devices.
- Developed several examples of how IoT devices can interact with blockchain to show
  various use cases where blockchain can be integrated into real life.

The work also included CI, adding and gathering logs from different users and their analysis via kibana and elasticsearch.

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