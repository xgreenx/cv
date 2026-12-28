# Anatolii Osetsymskyi

_Rust core engineer who worked on an Ethereum L2's node client, VM and parallel execution. Also C++ and Go. From Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network), an Ethereum L2, I led the Rust client team. It was 5 engineers on average and 8 at peak, out of Fuel's 50–60, and we built [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). Mainnet has run on our code since October 2024 and does about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)). At its peak in December 2024 the bridge held $318M ([DefiLlama](https://defillama.com/protocol/fuel-bridge)). The storage of the node is my design, and so are the forkless upgrades: mainnet has had 36 of them, and none of them halted it.

In 2025–2026 I built the backend of [o2](https://o2.app), an order-book exchange on Fuel. Outside traders have done over $1.7B in volume on it, and that is without our own market maker ([DefiLlama](https://defillama.com/dexs/o2-exchange)). Nearly all of Fuel's daily transactions are o2 orders now, about a third of them from our market maker.

I've worked on blockchains since 2018, and I'm the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) in `fuel-core`.

I'm looking for a role where I write the code, remote or in Portugal, and I prefer not to manage people. What I like is to come up with an idea, prototype it, benchmark it against the other options and make slow things fast.

## 🔧 Skills

- **Rust** is my main language. I write node clients, virtual machines, exchange backends and proc macros (ink!) in it.
- I've used **C/C++** and **Go** in production, and **TypeScript/JavaScript** on most projects.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. I designed the first protocol, reviewed the contracts and indexer and set up the AWS infrastructure. It launched in December 2026, and now I only make the final technical calls.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

I joined as a Rust Core Blockchain Developer. After 9 months I was promoted to Rust Core Team Lead of the client team.

**As a developer**
- Forkless upgrades are my design, and I built them too ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)). Before mainnet we had a lot of breaking changes, and each testnet from beta-1 to beta-5 was simply a new chain. Now the state transition runs as WASM, and one [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707) on chain moves every [node](https://github.com/FuelLabs/fuel-core/pull/1716) to the new version. We launched mainnet with it. Since then it has changed the state transition 25 times and the consensus parameters 11 times.
- When we started to optimize o2, it could do only 50 orders a second. When I left it was 400–500, and o2 had grown from 4 markets to 10 or 11. We sat down with the compiler team and went through what each side could improve. On their side it was the compiler's optimizations. On mine it was the VM and the gas costs, and the Merkle trees that the state transition kept for each contract. I designed a hash over the storage slots a transaction touches to use instead, and my team built it ([PR 3099](https://github.com/FuelLabs/fuel-core/pull/3099)). Storage writes got so much cheaper that I could ship a [gas-cost upgrade](https://github.com/FuelLabs/chain-configuration/pull/65) in November 2025, and an o2 order on mainnet went from 962k gas to 491k.
- I built [o2](https://o2.app)'s backend and its Rust client almost alone. At my last commit `git blame` gave me 80% of the Rust code. The backend indexes the chain, simulates the order book, submits transactions, streams events and handles rollbacks. I also wrote the market-making bot, which kept the spread between 0.15 and 5 bps. At peak it sent 100–150 transactions a second, but the average was 20–30, so as not to spam the chain.
- Fuel makes one block a second, and that is long for an exchange. So the block producer sends the result of each transaction over p2p as soon as it has executed it, and I added [subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074) to these pre-confirmations. An o2 trade gets one in 16 ms at p50, for the whole round trip from the client through the o2 server and a sentry node to the block producer. The p99 is 90 ms, because not all clients had the best setup. [Pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313) helped too: the Submitted status took 70–100 ms before them and a few milliseconds after.
- The VM got about 30% faster over two or three rounds of work. In one of them I replaced the interpreter's one big `match` over the opcodes with a trait that each opcode implements ([my commits](https://github.com/FuelLabs/fuel-vm/pull/904)). Other VMs keep a table of functions for this. Ours does the same job and the code is still readable. That round alone took a mainnet swap from 966 µs to 821 µs. I also tried a [batch of small optimizations](https://github.com/FuelLabs/fuel-vm/pull/986/commits/1da2f7f3c778c4b501888e8b56e5b33e370374f4). [Measured together](https://github.com/FuelLabs/fuel-vm/pull/986) they made compute-heavy transactions 22% faster, and the team merged them in parts ([994](https://github.com/FuelLabs/fuel-vm/pull/994), [995](https://github.com/FuelLabs/fuel-vm/pull/995)).
- Syncing 2 million blocks took 4 hours. Now it takes 20 minutes, because I made the node [fetch the next blocks](https://github.com/FuelLabs/fuel-core/pull/1916) while it executes the current ones.
- I designed how the node stores its data in RocksDB, with [typed tables](https://github.com/FuelLabs/fuel-core/pull/1576) and [separate databases](https://github.com/FuelLabs/fuel-core/pull/1629) for on-chain, off-chain and relayer data. [State rewind](https://github.com/FuelLabs/fuel-core/pull/1996) came later, and with it a node can execute an old block again. I also proposed [cold and hot storage charges](https://github.com/FuelLabs/fuel-vm/issues/983) and [slots that hold more than 32 bytes](https://github.com/FuelLabs/fuel-specs/issues/517). They are in the VM and the node, though o2's contracts hadn't moved to them by August 2026.
- Fault proving is my design too: how the challenge games work, who plays which role and what we prove in ZK. I made the executor [`no_std`](https://github.com/FuelLabs/fuel-core/pull/2040) and built the first prototype, [prover-poc](https://github.com/FuelLabs/prover-poc), which runs it inside SP1 on a block from a running node. In February 2025 we were 1–2 months from having it on testnet, and then the company shifted its focus.
- Parallel execution is the one I didn't finish. I wrote the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) in December 2024, and the executor in `fuel-core`'s master grew from my [skeleton branch](https://github.com/FuelLabs/fuel-core/compare/master...feature/paralel-executor-test). The hard part is the scheduler. I wrote a simulator and tried ten strategies in it, Block-STM and Calvin too, and the best on most workloads was my rw-lanes, where the longest chain of writes to one contract gets its own worker. In a local node with o2's contracts, 8 workers and a raised gas limit it did 1,670 orders a second, and Fuel's existing scheduler did 840 ([branch](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx)). Then the priorities changed and I was moved to other work, so none of this was on mainnet when I left.
- And some smaller pieces. The team built the block compression from my design doc ([PR 1609](https://github.com/FuelLabs/fuel-core/pull/1609)), and Fuel now posts about 3× fewer bytes to EigenDA than with gzip alone. My [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for TxPool v2 found many errors in how the pool tracked dependent transactions. For the Ethereum bridge I built retryable messages, in the [VM](https://github.com/FuelLabs/fuel-vm/pull/373) and the [node](https://github.com/FuelLabs/fuel-core/pull/1067).

**As the team lead**
- Led the team through the mainnet launch in October 2024 and every upgrade after it, including ZK opcodes, the new transaction pool and pre-confirmations.
- Most new features started on a call where I described the idea, often with an Excalidraw sketch, and then the engineers went to investigate it. For the bigger ones I wrote a prototype branch in `fuel-vm` or `fuel-core`, and we turned it into PRs one change at a time. It was like this with the VM [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) and with the [global state roots](https://github.com/FuelLabs/fuel-core/pull/2553#issuecomment-2595104323) for fault proving.
- I designed new opcodes and transactions, for example [`Upload`](https://github.com/FuelLabs/fuel-specs/pull/570). Such a change starts in the VM and `fuel-core`, and then the SDK and compiler teams have to build it too. For breaking upgrades I also worked with the RPC providers and partner teams.
- I decided how heavy the queries of the SDKs and the explorer can be. The GraphQL API now [rejects recursive queries](https://github.com/FuelLabs/fuel-core/pull/2330), and each endpoint costs as much as the time the node needs to serve it.
- Planned the roadmap and headcount with the CTO, and sometimes the CEO. Usually I came with an estimate of how long a feature would take with the people we had. I interviewed every engineer who joined the team, and once a candidate for a manager role directly under the CTO. I also set my engineers' raises, and the CTO approved them.
- Shared PagerDuty on-call with the monitoring and DevOps teams. It was forks, high CPU usage, missed transactions, and user reports about the transaction pool and the GraphQL API.
- The big restructuring of `fuel-core` started with my proposal on a daily sync. A colleague suggested ports and adapters ([RFC](https://github.com/FuelLabs/fuel-core/pull/663)), and we did the [migration](https://github.com/FuelLabs/fuel-core/pull/839) together on a shared screen. When one person was going to sleep, another one was driving.
- I moved other teams' repos to new `fuel-core` versions myself, like the [Rust SDK](https://github.com/FuelLabs/fuels-rs/commits?author=xgreenx), [Sway](https://github.com/FuelLabs/sway/commits?author=xgreenx) and [data systems](https://github.com/FuelLabs/data-systems/commits?author=xgreenx). For the TypeScript SDK I added [WASM bindings](https://github.com/FuelLabs/fuel-vm/pull/499) to `fuel-vm` and we published them to npm, so that team doesn't have to keep its own copy of the opcodes and types.
- Reviewed nearly 1,000 PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user). Sometimes I reworked the code myself and sent it as a PR to the author's branch, as with the [balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) and [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419).

**Rust Core Blockchain Developer** [Supercolony](https://supercolony.net) _(April 2021 – August 2022)_

I wrote WASM smart contracts on Polkadot for Supercolony and its portfolio companies, and worked on ink! itself.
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