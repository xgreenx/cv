# Anatolii Osetsymskyi

_Rust core engineer, Ethereum L2: node client, VM, parallel execution. Rust/C++/Go developer from Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network), an Ethereum L2, I designed the node's storage and its forkless upgrade system, which has taken mainnet through 36 upgrades without a halt, and I led the Rust client team (5 engineers, 8 at peak, of Fuel's 50–60 engineers) behind [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). Mainnet has run on our code since October 2024 and carries about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)). I planned the team's roadmap with the CTO and agreed breaking upgrades with RPC providers and partner teams.

I'm the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) in `fuel-core` and have worked on blockchains since 2018.

In 2025–2026 I built the backend of [o2](https://o2.app), the order-book exchange on Fuel. Outside traders have traded over $1.7B on it, not counting our own market maker ([DefiLlama](https://defillama.com/dexs/o2-exchange)), and its orders make up nearly all of Fuel's daily transactions.

I'm looking for a hands-on technical role, remote or in Portugal, and I'd rather not manage people. I like to prototype and benchmark the alternatives before the team builds one, and to speed up slow paths, like block sync from 4 hours to 20 minutes or, with the compiler team, o2 from 50 to 400–500 orders a second.

## 🔧 Skills

- **Rust** is my main language. I write node clients, virtual machines, exchange backends and proc macros (ink!) in it.
- I've used **C/C++** and **Go** in production, and **TypeScript/JavaScript** on most projects.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. I designed its first protocol, reviewed its contracts and indexer, and set up its AWS infrastructure. It launched in December 2026, and I now make only the final technical calls there.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

I started as a Rust Core Blockchain Developer and was promoted to Rust Core Team Lead of the client team after 9 months.

As a developer, I:
- Designed and built Fuel's forkless upgrades ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)). Before them, each testnet from beta-1 to beta-5 was a new chain. Mainnet launched with them and has taken 36 upgrades without a halt, 25 of them to the state transition and 11 to consensus parameters. The state transition runs as WASM, so an on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707) moves every [node](https://github.com/FuelLabs/fuel-core/pull/1716) to the new version, and [compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) check old and new nodes against each other. A node runs its native executor while its version matches the chain's and falls back to the WASM one, which is 3× slower, only when it does not.
- Built the backend of [o2](https://o2.app) almost alone: the chain indexer, order-book simulation, transaction submitter and Rust client, with real-time events and rollback handling. At my last commit, `git blame` gave me 80% of its Rust code. I also wrote its market-making bot, which kept the spread between 0.15 and 5 bps and sent 20–30 transactions a second on average and 100–150 at peak.
- Added [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to `fuel-core`. Fuel makes a block once a second, but its block producer sends each transaction's result over p2p as soon as it executes it. An o2 trade gets its pre-confirmation in 16 ms at p50 and 90 ms at p99, measured from the client through the o2 server and a sentry node to the block producer and back.
- Cut the wait for a transaction's Submitted status on mainnet from 70–100 ms to a few milliseconds by moving `fuel-core`'s client to [pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313), which removed a TCP+TLS handshake per subscription.
- Raised o2's throughput on Fuel from 50 to 400–500 orders a second by August 2026, with the compiler team, which let o2 grow from 4 markets to 10 or 11. I made the VM's execution about 30% faster over two or three rounds. In [one](https://github.com/FuelLabs/fuel-vm/pull/904), which a team member took to merge, I replaced the interpreter's one big `match` over opcodes with a trait implemented per opcode, so the compiler optimizes each opcode on its own. It cut a mainnet swap's execution from 966 µs to 821 µs. It works like the function table per opcode that other VMs such as revm use, and the code stays readable. [Another](https://github.com/FuelLabs/fuel-vm/pull/986/commits) started from my branch of micro-optimizations, which a team member grew to make o2's transactions 10% faster and compute-heavy ones 22%. We cut gas costs, mostly by replacing the per-contract Merkle trees in the state transition with a hash over the storage slots each transaction touches. I designed it, and a team member [built it](https://github.com/FuelLabs/fuel-core/pull/3099). The compiler's own optimizations gave the rest.
- Proposed comparing the FuelVM with PolkaVM, Polkadot's RISC-V interpreter, on Sway compiled to RISC-V. A team member ran the study and I reviewed its results. It showed that the big win was [fewer storage reads](https://github.com/FuelLabs/fuel-vm/issues/983) and [storage slots that hold more than 32 bytes](https://github.com/FuelLabs/fuel-specs/issues/517), both proposed in my issues, so we built both into the VM and the node. The compiler and o2's contracts had not moved to the new storage when I left.
- Cut the sync of 2 million blocks from 4 hours to 20 minutes by fetching the next blocks while the current ones execute ([PR](https://github.com/FuelLabs/fuel-core/pull/1916)).
- Designed the node's RocksDB storage, with [typed tables](https://github.com/FuelLabs/fuel-core/pull/1576) over the key-value store and [separate databases](https://github.com/FuelLabs/fuel-core/pull/1629) for on-chain, off-chain and relayer data. Added [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) for re-executing old blocks. It later let us fork mainnet, and a team member worked on a forking feature on top of it. In one [change](https://github.com/FuelLabs/fuel-core/pull/1141) I added a RocksDB row cache that made object loads 2× faster, and an `OptimizedContract` wrapper that cut contract deserialization from 53% to 10% of the profile.
- Proposed the block compression that lets Fuel post about 3× fewer bytes to EigenDA than gzip alone. I wrote its design doc, a team member built it ([PR](https://github.com/FuelLabs/fuel-core/pull/1609)), and I later drafted its [trait API](https://github.com/FuelLabs/fuel-vm/commit/54a3d65e1f9d7ec655dc1e51b3f82370eb807af2) and [split](https://github.com/FuelLabs/fuel-core/pull/2257) it into compression, decompression and registry.
- Co-designed the executor side of the bridge from Ethereum, which applies the L1 messages the relayer syncs from Ethereum blocks, and built retryable messages in the [VM](https://github.com/FuelLabs/fuel-vm/pull/373) and the [node](https://github.com/FuelLabs/fuel-core/pull/1067).
- Designed Fuel's fault proving: the challenge games, what the ZK proofs cover and the roles of each party. A team member wrote it up as a specification, and with another I designed the separate game that block compression needed. I built the first ZK prototype, [prover-poc](https://github.com/FuelLabs/prover-poc), that runs `fuel-core`'s own executor, which I made [`no_std`](https://github.com/FuelLabs/fuel-core/pull/2040), inside SP1 on a block from a running node. The second team member finished it, benchmarked every opcode in ZK to check that each fits and is priced right, and got bugs in SP1's and RISC Zero's precompiles fixed. At that point testnet was 1–2 months from running on fault proofs.
- Wrote the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) of Fuel's parallel block executor in December 2024. A team member continued on top of it, and the team later wrote the version in `fuel-core`'s master, which has not reached mainnet.
- Designed rw-lanes, a scheduler that puts the longest chain of writes to one contract on a worker of its own, and put it into `fuel-core`'s transaction pool behind a [flag](https://github.com/FuelLabs/fuel-core/commit/8c27685ee77b2848d3f800cd229515a68095cbeb) on a [branch](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx) that was planned for mainnet and not merged. On a local node with o2's contracts, 8 workers and an 8× block gas limit, it committed 1,670 orders a second against 840 for Fuel's existing scheduler on the same 4,000-order burst, and about 2,800 a second under 16,000 orders.
- Built a simulator of ten scheduling strategies, among them Fuel's existing scheduler, Block-STM and Calvin, on order-book, oracle, swap and other traffic. Counting the cost of splitting and merging state, rw-lanes was the fastest on five of six workloads. On eight workers, with o2 traffic spread evenly across books, it ran 5.75× faster than best-case sequential execution, against 1.9× for Fuel's existing scheduler.
- Wrote a [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for TxPool v2 that builds random graphs of dependent transactions. It let us refactor the pool and removed many internal errors in how it computed the state of its dependency tree. I also moved its [collision checks](https://github.com/FuelLabs/fuel-core/pull/2162/commits/47ebb4cbd5975e01f84a58af733aacdf38215d71) from storage into the pool.

As the team lead, I:
- Designed new opcodes, the VM memory rework and new transactions, such as [`Upgrade`](https://github.com/FuelLabs/fuel-specs/pull/567) and [`Upload`](https://github.com/FuelLabs/fuel-specs/pull/570), which went from my design through the VM and `fuel-core` to the SDKs and the compiler. I also set the GraphQL API's limits, which decide how heavy the SDKs' and the explorer's queries can be. I made the API [reject recursive queries](https://github.com/FuelLabs/fuel-core/pull/2330) and priced each endpoint from the node's measured time for it.
- Brought most new features to the team as a design on a call, often an Excalidraw sketch, for engineers to investigate. For bigger ones I wrote a prototype branch in `fuel-vm` or `fuel-core` and gave it to an engineer to turn into PRs one change at a time. The [VM optimizations](https://github.com/FuelLabs/fuel-vm/pull/986/commits), the [parallel executor's skeleton](https://github.com/FuelLabs/fuel-core/compare/master...feature/paralel-executor-test), the [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) and the fault-proving system's [global state roots](https://github.com/FuelLabs/fuel-core/pull/2553#issuecomment-2595104323) started from my branches.
- Sent my own PRs to the other teams' repos, such as the [Rust SDK](https://github.com/FuelLabs/fuels-rs/commits?author=xgreenx), [Sway](https://github.com/FuelLabs/sway/commits?author=xgreenx) and [data systems](https://github.com/FuelLabs/data-systems/commits?author=xgreenx) to move them to new `fuel-core` versions, with tests. I also added [WASM bindings](https://github.com/FuelLabs/fuel-vm/pull/499) for `fuel-vm`'s `fuel-asm` and `fuel-types` crates, published to npm, so the TypeScript SDK uses the VM's own opcode and type definitions instead of a copy.
- Led the team through the mainnet launch and each upgrade after it, which brought ZK opcodes, a new transaction pool and pre-confirmations.
- Planned the client team's roadmap and headcount with the CTO, and sometimes the CEO, usually from my estimates of how long each feature would take. I also decided my engineers' raises, which went to the CTO for approval.
- Shared PagerDuty on-call for the live networks with the monitoring and DevOps teams. On call I fixed forks, high CPU use and missed transactions, and dug into user reports about the transaction pool and GraphQL API.
- Started the `fuel-core` restructuring. I proposed it at a daily sync, a colleague suggested ports and adapters ([RFC](https://github.com/FuelLabs/fuel-core/pull/663)), and we did the [migration](https://github.com/FuelLabs/fuel-core/pull/839) together on a shared screen, with someone taking over whenever another went to sleep.
- Interviewed every engineer who joined the team, and sat on the panel for a manager working with the CTO.
- Reviewed nearly 1,000 PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user), and sometimes reworked a change myself as a PR to the author's branch, like the [balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) or [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419), which the author then finished.

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

WASM smart contracts and ink! itself on Polkadot, for Supercolony and its portfolio companies.
- Built [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts), the first library of standard WASM contracts in the Polkadot community (OpenZeppelin for ink!). ArtZero, RMRK, Phala, Starlay Finance and Astar built contracts on it, and its crates have over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- Landed [23 PRs](https://github.com/use-ink/ink/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx) in ink! itself (2021–2023). Among them I simplified its [storage syntax](https://github.com/use-ink/ink/pull/1331) and made contracts smaller by splitting [push and pull](https://github.com/use-ink/ink/pull/1174) out of the dispatch.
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
- Wrote the first version of the DFMS, with new chain plugins that connect it to the blockchain, and updated the [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk) to match.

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