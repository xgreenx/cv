# Anatolii Osetsymskyi

_Rust core engineer who worked on an Ethereum L2's node client, VM and parallel execution. Also C++ and Go. From Ukraine, living in Portugal (Lisbon area)_  🇺🇦

[Email](mailto:xgreenx9999@gmail.com) / [LinkedIn](https://www.linkedin.com/in/aostesymskyi/) / [GitHub](https://github.com/xgreenx) / [Telegram](https://t.me/xgreenx99) / +380663944720

At [Fuel](https://fuel.network), an Ethereum L2, I led the Rust client team. It was 5 engineers on average and 8 at peak, out of Fuel's 50–60, and we built [`fuel-core`](https://github.com/FuelLabs/fuel-core), the [FuelVM](https://github.com/FuelLabs/fuel-vm) and its [specification](https://github.com/FuelLabs/fuel-specs). Mainnet has run on our code since October 2024 and does about 6 million transactions a day ([ETHBEAT](https://ethbeat.org/layer2s/projects/fuel)). At its peak in December 2024 the bridge held $318M ([DefiLlama](https://defillama.com/protocol/fuel-bridge)). The network has been through 36 upgrades so far.

In 2025–2026 I built the backend of [o2](https://o2.app), an order-book exchange on Fuel. Outside traders have done over $1.7B in volume on it ([DefiLlama](https://defillama.com/dexs/o2-exchange)). Nearly all of Fuel's daily transactions are o2 orders now, about a third of them from our market maker.

I've worked on blockchains since 2018, and I'm the [top committer](https://github.com/FuelLabs/fuel-core/graphs/contributors) in `fuel-core`.

I'm looking for a role where I write the code, remote or in Portugal, and I prefer not to manage people.

## 🔧 Skills

- **Rust** is my main language. I write node clients, virtual machines, exchange backends and proc macros (ink!) in it.
- I've used **C/C++** and **Go** in production, and **TypeScript/JavaScript** on most projects.

## 💼 Work experience

**Own project** _(September 2026 – now)_: co-founded [handles.link](https://handles.link), which sends crypto to an X, Google or GitHub handle. I designed the first protocol, reviewed the contracts and indexer and set up the AWS infrastructure. It launched in December 2026, and now I only make the final technical calls.

**Rust Core Team Lead** [Fuel](https://fuel.network) _(August 2022 – August 2026)_

I joined as a Rust Core Blockchain Developer. After 9 months I was promoted to Rust Core Team Lead of the client team.

**As a developer**

I built [o2](https://o2.app)'s backend and its Rust client almost alone. At my last commit `git blame` gave me 80% of the Rust code. I also wrote a market-making bot for it. At peak it sent 100–150 transactions a second, but the average was 20–30, so as not to spam the chain. When we started to optimize, o2 could do only 50 orders a second. We sat down with the compiler team and went through everything that could be faster. Removing the Merkle trees that the state transition kept for each contract helped a lot. I designed what replaced them, a hash over the storage slots that a transaction touches, and my team built it ([PR 3099](https://github.com/FuelLabs/fuel-core/pull/3099)). With the new [gas costs](https://github.com/FuelLabs/chain-configuration/pull/65) an o2 order went from 962k gas to 491k. The rest came from the VM and the compiler. When I left it was 400–500 orders a second, and o2 had grown from 4 markets to 10 or 11.

Parallel execution is the one I didn't finish. I wrote the [first prototype](https://github.com/FuelLabs/fuel-core/commit/7615f6f6fbb80665b93f44c770fca7d47f9fadf7) in December 2024, and the executor in `fuel-core`'s master grew from my [skeleton branch](https://github.com/FuelLabs/fuel-core/compare/master...feature/paralel-executor-test). Near the end I worked on the scheduler for it in my free time. I tried ten strategies in a simulator, Block-STM and Calvin too, and the best on most workloads was my own, rw-lanes. It gives the longest chain of writes to one contract a worker of its own. In a local node with o2's contracts it did 1,670 orders a second ([branch](https://github.com/FuelLabs/fuel-core/commits/feature/handle-multi-contract-txs?author=xgreenx)). Fuel's existing scheduler did 840 there, with the same raised gas limit. Then the priorities changed and I was moved to other work, so none of this was on mainnet when I left.

Forkless upgrades are my design ([issue](https://github.com/FuelLabs/fuel-core/issues/1547), [spec](https://github.com/FuelLabs/fuel-specs/pull/567)). Before mainnet we had a lot of breaking changes, and each testnet from beta-1 to beta-5 was simply a new chain. Now the state transition runs as WASM, and one [`Upgrade` transaction](https://github.com/FuelLabs/fuel-vm/pull/707) on chain moves every [node](https://github.com/FuelLabs/fuel-core/pull/1716) to the new version.

And some smaller pieces:
- VM about 30% faster, over two or three rounds. In one of them I turned the one big `match` over the opcodes into a [trait](https://github.com/FuelLabs/fuel-vm/pull/904), and a mainnet swap went from 966 µs to 821 µs.
- A [batch of small optimizations](https://github.com/FuelLabs/fuel-vm/pull/986/commits/1da2f7f3c778c4b501888e8b56e5b33e370374f4) in the VM ([986](https://github.com/FuelLabs/fuel-vm/pull/986)), merged in parts ([994](https://github.com/FuelLabs/fuel-vm/pull/994), [995](https://github.com/FuelLabs/fuel-vm/pull/995)).
- Block sync: 4 hours → 20 minutes for 2 million blocks. The node now [fetches blocks in parallel](https://github.com/FuelLabs/fuel-core/pull/1916) and doesn't wait until the last ones are executed.
- [Pre-confirmation subscriptions](https://github.com/FuelLabs/fuel-core/pull/3074). An o2 trade gets its pre-confirmation in 16 ms at p50. The p99 is 90 ms, because not all clients had the best setup.
- [Pooled connections](https://github.com/FuelLabs/fuel-core/pull/3313) in the client.
- Storage of the node in RocksDB: [typed tables](https://github.com/FuelLabs/fuel-core/pull/1576), [separate databases](https://github.com/FuelLabs/fuel-core/pull/1629), and later [state rewind](https://github.com/FuelLabs/fuel-core/pull/1996), to execute old blocks again.
- [Cold and hot storage charges](https://github.com/FuelLabs/fuel-vm/issues/983) and [slots that hold more than 32 bytes](https://github.com/FuelLabs/fuel-specs/issues/517), my two proposals for the VM.
- Fault proving: I designed the challenge games and wrote the first prototype, [prover-poc](https://github.com/FuelLabs/prover-poc), with our [`no_std`](https://github.com/FuelLabs/fuel-core/pull/2040) executor inside SP1.
- Design of the block compression ([PR 1609](https://github.com/FuelLabs/fuel-core/pull/1609)). About 3× fewer bytes to EigenDA than with gzip alone.
- A [fuzzer](https://github.com/FuelLabs/fuel-core/pull/2162/commits/8a746bf26f7ad5cdbbd71eaf90aa5bc758a1e6af) for TxPool v2. It found a lot of errors.
- Retryable messages of the Ethereum bridge ([VM](https://github.com/FuelLabs/fuel-vm/pull/373), [node](https://github.com/FuelLabs/fuel-core/pull/1067)).

**As the team lead**

We launched mainnet in October 2024 and then shipped every upgrade after it, including ZK opcodes, the new transaction pool and pre-confirmations. It was not due to my leadership skills. The team was simply good and was able to manage (almost) on its own.

- Most new features started on a call where I described the idea, often with an Excalidraw sketch, and then the engineers went to investigate it. For the bigger ones I wrote a prototype branch, and we turned it into PRs one change at a time, like the VM [memory rework](https://github.com/FuelLabs/fuel-vm/pull/697/commits) and the [global state roots](https://github.com/FuelLabs/fuel-core/pull/2553#issuecomment-2595104323).
- New opcodes and transactions, for example [`Upload`](https://github.com/FuelLabs/fuel-specs/pull/570). The SDK and compiler teams then had to build them too.
- GraphQL API: [no recursive queries](https://github.com/FuelLabs/fuel-core/pull/2330). I measured every endpoint and priced it by how long the node works on it.
- Roadmap and headcount with the CTO, and sometimes the CEO. Usually I came with an estimate of how long a feature would take with the people we had.
- Interviewed every engineer who joined the team, and once a candidate for a manager role directly under the CTO. Set my engineers' raises, which the CTO approved.
- PagerDuty on-call with the monitoring and DevOps teams. It was forks, high CPU usage, missed transactions, and user reports about the transaction pool and the GraphQL API.
- The big restructuring of `fuel-core` started with my proposal on a daily sync. A colleague suggested ports and adapters ([RFC](https://github.com/FuelLabs/fuel-core/pull/663)), and we did the [migration](https://github.com/FuelLabs/fuel-core/pull/839) together on a shared screen. When one person was going to sleep, another one was driving.
- Moved other teams' repos to new `fuel-core` versions: [Rust SDK](https://github.com/FuelLabs/fuels-rs/commits?author=xgreenx), [Sway](https://github.com/FuelLabs/sway/commits?author=xgreenx), [data systems](https://github.com/FuelLabs/data-systems/commits?author=xgreenx).
- [WASM bindings](https://github.com/FuelLabs/fuel-vm/pull/499) of `fuel-vm` on npm, so the TypeScript SDK team doesn't have to duplicate the code.
- Reviewed nearly 1,000 PRs in [fuel-core](https://github.com/FuelLabs/fuel-core/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user) and [fuel-vm](https://github.com/FuelLabs/fuel-vm/pulls?q=is%3Apr+reviewed-by%3Axgreenx+-author%3Axgreenx+-author%3Aapp%2Fdependabot+-author%3Aapp%2Fgithub-actions+-author%3Aapp%2Ffuel-service-user). Sometimes I reworked the code myself and sent it to the author's branch, as with the [balances index](https://github.com/FuelLabs/fuel-core/pull/2465), [coins-to-spend codec](https://github.com/FuelLabs/fuel-core/pull/2529) and [multi-get](https://github.com/FuelLabs/fuel-core/pull/2419).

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