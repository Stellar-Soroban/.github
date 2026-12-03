<p align="center">
  <img alt="Stellar/Soroban" src="https://raw.githubusercontent.com/Stellar-Soroban/.github/main/assets/logo.svg" width="112" height="112">
</p>

<h1 align="center">Stellar/Soroban</h1>

<p align="center">
  <em>On-chain applications built in the open on Stellar, with contracts written in Soroban.</em>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Stellar-Soroban/.github/main/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Stellar-Soroban/.github/main/assets/banner-light.svg">
    <img alt="Stellar/Soroban — on-chain applications, built in the open" src="https://raw.githubusercontent.com/Stellar-Soroban/.github/main/assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <img alt="Stellar" src="https://img.shields.io/badge/Stellar-0B0A14?style=flat-square&logo=stellar&logoColor=white">
  <img alt="Soroban" src="https://img.shields.io/badge/Soroban-7D00FF?style=flat-square&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
</p>

---

Three applications so far, all running on Stellar testnet: one sells tickets on chain, one raises money for a campaign on chain, and one rolls dice that the house cannot rig. The contracts are small, the front ends are ordinary web apps, and the wallet is Freighter.

## Projects

| Project | What it does | Stack | License |
| --- | --- | --- | --- |
| **[stellar-seat](https://github.com/Stellar-Soroban/stellar-seat)** | Event ticketing and ticket resale where the ticket is a contract entry, so resale rules are enforced by code instead of a database | Soroban · Next.js · Prisma | Apache-2.0 |
| **[lumenraise](https://github.com/Stellar-Soroban/lumenraise)** | A campaign contract that holds contributions until its goal, with a Next.js front end for backers | Soroban · Next.js · Freighter | MIT |
| **[trueroll](https://github.com/Stellar-Soroban/trueroll)** | A provably fair dice game: the house commits to its secret before you bet and reveals it afterwards, so the roll cannot be chosen in hindsight — [play it live](https://stellar-soroban.github.io/trueroll/) | Soroban · Express · React | MIT |

Issues across these repositories are labelled by area and difficulty. If you are new, start with a `good first issue`; if you want something substantial, the `difficulty: medium` and `difficulty: hard` labels are honest about size.

## How we work

- **Contract first.** The Soroban contract is the source of truth; the database and the UI follow it. A change that only exists in the front end is a bug waiting to happen.
- **Tests before merge.** Rust tests for the contract, unit tests for the front end, and CI on every pull request. A red pipeline is the author's problem to fix, not the reviewer's.
- **Readable history.** One logical change per pull request, a message that says what changed and why, and a reference to the issue it closes.

## Contributing

1. Find an issue you want, and say so in a comment so nobody duplicates it.
2. Fork, branch from `main`, and keep the change inside the scope of the issue.
3. Run the tests the repository documents before you open the pull request.
4. Open the pull request against `main` and describe what you changed and how you checked it.
5. Reviews are specific: what is wrong, why it matters, and what would make it right.

Everyone who lands work is credited in the repository's history and, where the project keeps one, in its contributor list — trueroll has a [CONTRIBUTORS.md](https://github.com/Stellar-Soroban/trueroll/blob/main/CONTRIBUTORS.md).

## Security

Do not open a public issue for a vulnerability. Use the repository's private advisory form (**Security → Report a vulnerability**), and give us a chance to fix it before it is discussed in public.

## License

Each repository states its own license: **Apache-2.0** for stellar-seat, **MIT** for lumenraise, trueroll and this profile.

<p align="center">
  <sub>Maintained by the Stellar/Soroban contributors</sub>
</p>
