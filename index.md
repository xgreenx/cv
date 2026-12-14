# Anatolii Osetsymskyi

_Rust core engineer on an Ethereum L2's node client, VM and parallel execution. Rust/C++/Go developer from Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network), an Ethereum L2, I led the Rust client team (5 engineers, 8 at peak, out of Fuel's 50–60 engineers) that builds [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). I designed the node's storage and the forkless upgrade system that has taken mainnet through 36 upgrades without a halt. Mainnet has run on our code since October 2024 and carries about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)). Its bridge peaked at $318M in December 2024 ([DefiLlama](https://defillama.com/protocol/fuel-bridge)). I worked out each breaking upgrade with the RPC providers and partner teams.

I'm the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) in `fuel-core` and have worked on blockchains since 2018.

In 2025–2026 I built the backend of [o2](https://o2.app), the order-book exchange on Fuel. Outside traders have done over $1.7B in volume on it, not counting our market maker ([DefiLlama](https://defillama.com/dexs/o2-exchange)). Its orders make up nearly all of Fuel's daily transactions, and our market maker sends about a third of them.

I'm looking for a role where I write the code, remote or in Portugal, and I'd rather not manage people. I like to prototype and benchmark the options before the team picks one, and to make slow code fast.

## 🔧 Skills

- **Rust** is my main language. I write node clients, virtual machines, exchange backends and proc macros (ink!) in it.
- I've used **C/C++** and **Go** in production, and **TypeScript/JavaScript** on most projects.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. I designed the first protocol, reviewed the contracts and indexer and set up the AWS infrastructure. It launched in December 2026, and now I only make the final technical calls.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

I started as a Rust Core Blockchain Developer and was promoted to Rust Core Team Lead of the client team after 9 months.

As a developer, I:
- Designed and built Fuel's forkless upgrades ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)). Before them, each testnet from beta-1 to beta-5 was a new chain. Mainnet launched with them. Since then 25 upgrades have changed the state transition and 11 the consensus parameters. The state transition runs as WASM, so one on-chain [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707) moves every [node](https://github.com/FuelLabs/fuel-core/pull/1716) to the new version. A node runs its native executor while its version matches the chain's, and the 3× slower WASM one when it does not. [Compatibility tests](https://github.com/FuelLabs/fuel-core/pull/1895) run old and new nodes against each other.
- With the compiler team, raised o2's throughput on Fuel from 50 to 400–500 orders a second by August 2026, enough for o2 to grow from 4 markets to 10 or 11. I designed a hash over the storage slots each transaction touches to replace the per-contract Merkle trees in the state transition, and a teammate built it in [PR 3099](https://github.com/FuelLabs/fuel-core/pull/3099). It made storage writes cheap enough to reprice. The [gas-cost upgrade](https://github.com/FuelLabs/chain-configuration/pull/65) I then shipped cut an o2 order's gas on mainnet from 962k to 491k, about half (November 2025). The rest of the gain came from the faster VM and the compiler's optimizations.
- Made the VM's execution about 30% faster across workloads, over two or three rounds. I replaced the interpreter's one big `match` over opcodes with a trait per opcode, so the compiler optimizes each opcode on its own. A mainnet swap went from 966 µs to 821 µs ([PR, my commits](https://github.com/FuelLabs/fuel-vm/pull/904)). A teammate reworked my [micro-optimization prototype](https://github.com/FuelLabs/fuel-vm/pull/986/commits/1da2f7f3c778c4b501888e8b56e5b33e370374f4) in [986](https://github.com/FuelLabs/fuel-vm/pull/986) and landed it as [990](https://github.com/FuelLabs/fuel-vm/pull/990), [994](https://github.com/FuelLabs/fuel-vm/pull/994) and [995](https://github.com/FuelLabs/fuel-vm/pull/995). They made o2's transactions 10% faster and compute-heavy ones 22%.
- Designed the node's RocksDB storage, with [typed tables](https://github.com/FuelLabs/fuel-core/pull/1576) over the key-value store and [separate databases](https://github.com/FuelLabs/fuel-core/pull/1629) for on-chain, off-chain and relayer data. Added [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996) for re-executing old blocks, and later it let us fork mainnet. A RocksDB row cache I added made object loads 2× faster, and an `OptimizedContract` wrapper cut contract deserialization from 53% to 10% of the profile ([PR 1141](https://github.com/FuelLabs/fuel-core/pull/1141)).
- The sync of 2 million blocks went from 4 hours to 20 minutes once I made the node fetch the next blocks while the current ones execute ([PR 1916](https://github.com/FuelLabs/fuel-core/pull/1916)).
- Proposed the block compression that lets Fuel post about 3× fewer bytes to EigenDA than gzip alone and wrote its design doc; a teammate built it in [PR 1609](https://github.com/FuelLabs/fuel-core/pull/1609). I then drafted its [trait API](https://github.com/FuelLabs/fuel-vm/commit/54a3d65e1f9d7ec655dc1e51b3f82370eb807af2) and [split](https://github.com/FuelLabs/fuel-core/pull/2257) it into compression, decompression and registry.
- Co-designed the executor side of the Ethereum bridge, which applies the messages the relayer syncs from Ethereum blocks, and built retryable messages in the [VM](https://github.com/FuelLabs/fuel-vm/pull/373) and the [node](https://github.com/FuelLabs/fuel-core/pull/1067).
- Built [o2](https://o2.app)'s backend and its Rust client almost alone. At my last commit, `git blame` gave me 80% of its Rust code. The backend indexes the chain, simulates the order book, submits transactions, streams events in real time and handles rollbacks.
- Wrote o2's market-making bot. It kept the spread between 0.15 and 5 bps and sent 20–30 transactions a second on average, 100–150 at peak.
- Added [pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to `fuel-core`. Fuel makes a block once a second, but its block producer sends each transaction's result over p2p as soon as it executes the transaction. An o2 trade gets its pre-confirmation in 16 ms at p50 and 90 ms at p99, round trip from the client through the o2 server and a sentry node to the block producer.
- Moved `fuel-core`'s client to [pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313), so a subscription no longer opens with a TCP+TLS handshake. On mainnet a transaction's Submitted status came in a few milliseconds instead of 70–100 ms.
- For TxPool v2 I wrote a [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) that builds random graphs of dependent transactions. It let us refactor the pool and fix many errors in how it computed the state of its dependency tree. I moved its [collision checks](https://github.com/FuelLabs/fuel-core/pull/2162/commits/47ebb4cbd5975e01f84a58af733aacdf38215d71) from storage into the pool.
- Designed Fuel's fault proving, from its challenge games and each party's role in them to what the ZK proofs cover. Block compression needed a separate game, which I co-designed. I made `fuel-core`'s executor [`no_std`](https://github.com/FuelLabs/fuel-core/pull/2040) and built the first ZK prototype, [prover-poc](https://github.com/FuelLabs/prover-poc), which runs that executor inside SP1 on a block from a running node. In February 2025 testnet was 1–2 months from running on fault proofs, and then the company shifted its focus.
- Designed rw-lanes, a scheduler that puts the longest chain of writes to one contract on a worker of its own. On a local node with o2's contracts, 8 workers and an 8× block gas limit, it committed 1,670 orders a second against 840 for Fuel's existing scheduler on the same 4,000-order burst ([flag](https://github.com/FuelLabs/fuel-core/commit/8c27685ee77b2848d3f800cd229515a68095cbeb), [branch](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx)).
- To compare it, I wrote a simulator of ten scheduling strategies, Block-STM and Calvin among them, that counts the cost of splitting and merging state. In it rw-lanes was fastest on five of six workloads. On o2 traffic spread evenly across books it ran 5.75× faster than best-case sequential execution, against 1.9× for the existing scheduler.
- The [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) of Fuel's parallel block executor, in December 2024, was mine. The version in `fuel-core`'s master grew from my [skeleton branch](https://github.com/FuelLabs/fuel-core/compare/master...feature/paralel-executor-test). Neither it nor rw-lanes had reached mainnet when I left.
- Proposed a study comparing the FuelVM with PolkaVM on Sway compiled to RISC-V. It showed the big win was two of my proposals, [cold and hot storage charges](https://github.com/FuelLabs/fuel-vm/issues/983) and [storage slots that hold more than 32 bytes](https://github.com/FuelLabs/fuel-specs/issues/517). We built both into the VM and the node, though the compiler and o2's contracts had not moved to them by August 2026.

As the team lead, I:
- Led the client team through the mainnet launch in October 2024 and every upgrade after it, including ZK opcodes, the new transaction pool and pre-confirmations.
- Designed new opcodes and transactions such as [`Upload`](https://github.com/FuelLabs/fuel-specs/pull/570). My team built them into the VM and `fuel-core`, and the SDK and compiler teams built them into theirs.
- Set the GraphQL API's limits on how heavy the SDKs' and the explorer's queries can be. I made the API [reject recursive queries](https://github.com/FuelLabs/fuel-core/pull/2330) and priced each endpoint by how long the node takes to serve it.
- Planned the client team's roadmap and headcount with the CTO, and sometimes the CEO, usually from my estimates of how long each feature would take. I set my engineers' raises for the CTO to approve.
- Started most new features with a design on a call, often an Excalidraw sketch, for the engineers to investigate. For bigger ones I wrote a prototype branch in `fuel-vm` or `fuel-core` to be turned into PRs one change at a time, as with the VM [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) and the fault-proving system's [global state roots](https://github.com/FuelLabs/fuel-core/pull/2553#issuecomment-2595104323).
- Sent PRs to other teams' repos, such as the [Rust SDK](https://github.com/FuelLabs/fuels-rs/commits?author=xgreenx), [Sway](https://github.com/FuelLabs/sway/commits?author=xgreenx) and [data systems](https://github.com/FuelLabs/data-systems/commits?author=xgreenx), to move them to new `fuel-core` versions. For the TypeScript SDK I added [WASM bindings](https://github.com/FuelLabs/fuel-vm/pull/499) for `fuel-vm`'s `fuel-asm` and `fuel-types` crates, published to npm, so it uses the VM's opcode and type definitions instead of a copy.
- Shared PagerDuty on-call for the live networks with the monitoring and DevOps teams. On call I fixed forks, high CPU use and missed transactions, and dug into user reports about the transaction pool and GraphQL API.
- Started the `fuel-core` restructuring. I proposed it at a daily sync, a colleague suggested ports and adapters ([RFC](https://github.com/FuelLabs/fuel-core/pull/663)), and we did the [migration](https://github.com/FuelLabs/fuel-core/pull/839) together on a shared screen, with someone taking over whenever another went to sleep.
- Interviewed every engineer who joined the team, and a candidate for a manager role directly under the CTO.
- Reviewed nearly 1,000 PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user). Some I reworked myself as a PR to the author's branch, such as the [balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) and [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

WASM smart contracts and ink! itself on Polkadot, for Supercolony and its portfolio companies.
- Built [OpenBrush](https://github.com/Supercolony-net/openbrush-contracts), the first library of standard WASM contracts in the Polkadot community (OpenZeppelin for ink!). ArtZero, RMRK, Phala, Starlay Finance and Astar built contracts on it, and its crates have over 20,000 downloads on [crates.io](https://crates.io/crates/openbrush).
- Landed [23 PRs](https://github.com/use-ink/ink/pulls?q=is%3Apr+is%3Amerged+author%3Axgreenx) in ink! itself (2021–2023), among them a simpler [storage syntax](https://github.com/use-ink/ink/pull/1331) and smaller contracts from splitting [push and pull](https://github.com/use-ink/ink/pull/1174) out of the dispatch.

**Go/C++/Rust Core Blockchain Developer** [ProximaX](https://www.proximax.io) _(April 2020 – April 2021)_: made execution parallel in DFMS, a decentralized storage on a blockchain, and wrote its storage protocol, C++ chain plugins and an [AssemblyScript SDK](https://github.com/proximax-storage/ts-xpx-supercontract-sdk) for smart contracts.

**C++/Go Blockchain Developer** [482.solutions](https://482.solutions) _(August 2018 – April 2020)_: customized the NEM blockchain through plugins, made common transactions 3× faster, and wrote the first version of DFMS and much of the chain's [Golang SDK](https://github.com/proximax-storage/go-xpx-chain-sdk).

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