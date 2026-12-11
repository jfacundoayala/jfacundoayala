<img width="100%" src="assets/header.svg" alt="Juan Facundo Ayala · Stellar + Soroban builder · Code + Law + Traceability">

<h3 align="center">I build Stellar contracts where the money follows the rule,<br>and every claim links to a public transaction.</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/jfacundoayala/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.instagram.com/jfacundoayala"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://github.com/jfacundoayala?tab=repositories"><img src="https://img.shields.io/badge/Stellar_repos-FDDA24?style=for-the-badge&logo=stellar&logoColor=black" alt="Stellar repositories"></a>
</p>

## 👋 About me

<p align="center"><b>Stellar builder · Code + Law + Traceability</b><br><sub>8 Stellar builds · 6 hackathons &amp; ideathons in 2 months · 🥉 3rd place at NEA TECH</sub></p>

Builder from **Resistencia, Chaco, Argentina**. I build software by **directing Claude Code**: I define the problem, research the real-world rules behind it, review every change and verify it on-chain before calling it done.

I focus on **Stellar and Soroban** because they let me write the rule that protects people into a contract that nobody can quietly change. Before writing code I study the law and the money flow of the problem (rent deposits, donations, artist payments), and every project ships with its **sources, its Testnet transactions and its tests**. My background is **traceability**: being able to follow the full history of every piece of data and every payment (where it came from, who recorded it, what changed and when) so that anyone can check it without trusting me.

## 🎯 Current focus

My three flagship builds, in order:

- 🛰️ **[BAQUI](https://baqui-nasa.vercel.app)**: NASA radar that tells rescue teams if a rural road is passable after the rain (team project)
- 🏠 **[Fidedigno](https://github.com/jfacundoayala/fidedigno)**: rent deposits in stablecoins that return to the tenant unless a claim is proven
- 🎨 **[UMBRAL](https://github.com/jfacundoayala/UMBRAL)**: a museum that splits every visit's payment between artist, institution and platform in one transaction
- ✅ **Verifiable builds** across them: GitHub-attested (SEP-55) in Fidedigno, byte-for-byte reproducible (SEP-58, Stellar's new reproducible-build standard) in UMBRAL

## 🚀 Flagship projects

<table>
  <tr>
    <td width="46%" valign="top"><a href="https://baqui-nasa.vercel.app"><img src="assets/baqui.jpg" width="100%" alt="BAQUI live app"></a></td>
    <td width="54%" valign="top">
      <h3>🛰️ BAQUI</h3>
      <img src="https://img.shields.io/badge/NASA_Space_Apps-2026-0B3D91?style=flat-square&logo=nasa&logoColor=white" alt="NASA Space Apps 2026"> <img src="https://img.shields.io/badge/Dancing_with_the_SARs-challenge-64748B?style=flat-square" alt="Dancing with the SARs">
      <p><b>Is the rural road passable after the rain?</b> In Chaco, a road that looks fine on a map can be mud after a storm, and rescue teams and NGOs often find out on arrival. BAQUI reads NASA-ISRO's <b>NISAR radar</b>, which sees through clouds, and answers segment by segment <i>before</i> anyone is dispatched.</p>
      <p>Real measurement over <b>1,201.7 km</b> of dirt roads: +1.35 dB of echo on the roads after the rain, cross-checked against IMERG, SMAP, OPERA and Sentinel-1. Team project for NASA Space Apps 2026; I built most of the web app with Claude Code (32 of 35 commits).</p>
      <p><img src="https://img.shields.io/badge/NISAR-0B3D91?style=flat-square&logo=nasa&logoColor=white" alt="NISAR"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white" alt="OpenStreetMap"></p>
      <a href="https://baqui-nasa.vercel.app">🌐 Live app</a> · <a href="https://github.com/thomasskarp/baqui-space-app">🔗 Repo</a>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top"><a href="https://fidedigno-codember.vercel.app"><img src="assets/fidedigno.jpg" width="100%" alt="Fidedigno live app"></a></td>
    <td width="54%" valign="top">
      <h3>🏠 Fidedigno</h3>
      <img src="https://img.shields.io/badge/Stellar_Codember_Perú-2026-FDDA24?style=flat-square&labelColor=0F0F0F" alt="Stellar Codember Peru 2026"> <img src="https://img.shields.io/badge/contract-Verified_Build-22C55E?style=flat-square" alt="Verified Build">
      <p><b>A rent deposit that cannot be held hostage.</b> The money, in soles on Stellar, sits in a contract instead of with the landlord. Any claim against it needs proof (the SHA-256 of the evidence), an arbiter can rule, and <b>every state has a default exit</b>: if nobody acts in time, the deposit goes back to the tenant.</p>
      <p>Three complete cases run on Testnet and are linked from the repo: an arbitration award, an automatic 100% refund triggered by a third party, and a signed settlement. The contract is a GitHub-attested <b>Verified Build</b> (SEP-55), and the repo keeps a public log of the independent reviews it went through.</p>
      <p><img src="https://img.shields.io/badge/Soroban-0F0F0F?style=flat-square&logo=stellar&logoColor=white" alt="Soroban"> <img src="https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust"> <img src="https://img.shields.io/badge/Stellar_Raven-FDDA24?style=flat-square&logoColor=black" alt="Stellar Raven"></p>
      <a href="https://fidedigno-codember.vercel.app">🌐 Live app</a> · <a href="https://stellar.expert/explorer/testnet/contract/CCYHYD6MZ52SONJJWAAXZGETMHC3JQVPEXAQDT6JCQCQMQJLBWURKIFC">⛓️ Contract</a> · <a href="https://github.com/jfacundoayala/fidedigno">🔗 Repo</a>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top"><a href="https://umbralmuseo.vercel.app"><img src="assets/umbral.jpg" width="100%" alt="UMBRAL live app"></a></td>
    <td width="54%" valign="top">
      <h3>🎨 UMBRAL</h3>
      <img src="https://img.shields.io/badge/FLAT_2026-BAF_×_Stellar-FDDA24?style=flat-square&labelColor=0F0F0F" alt="FLAT 2026 BAF x Stellar"> <img src="https://img.shields.io/badge/Soroban-2_contracts-3B3D28?style=flat-square" alt="2 Soroban contracts">
      <p><b>The museum that pays its artists.</b> Entry is free. Each 5 USDC "footprint" a visitor leaves is <b>split in the same payment</b> between the artist, the institution and UMBRAL, so nobody waits for a settlement. In return the visitor gets an "Estuve ahí" ("I was there") coin.</p>
      <p>Two Soroban contracts, both <b>reproducible byte for byte</b> (SEP-58) with public build runs, so anyone can check that the code on the network is the code in the repo. There is a 2-minute walkthrough of the full flow.</p>
      <p><img src="https://img.shields.io/badge/Soroban-0F0F0F?style=flat-square&logo=stellar&logoColor=white" alt="Soroban"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/USDC-2775CA?style=flat-square" alt="USDC"></p>
      <a href="https://umbralmuseo.vercel.app">🌐 Live app</a> · <a href="https://umbralmuseo.vercel.app/recorrido">▶️ 2-min walkthrough</a> · <a href="https://github.com/jfacundoayala/UMBRAL">🔗 Repo</a>
    </td>
  </tr>
</table>

## 🧱 More builds

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://brasafund.vercel.app"><img src="assets/brasa.jpg" width="100%" alt="brasa live app"></a>
      <h4>🔥 brasa</h4>
      <sub>Two NASA satellites confirm a fire → a Soroban contract pays USDC to the fire station in one transaction. No withdraw function.</sub><br>
      <sub><a href="https://brasafund.vercel.app">App</a> · <a href="https://stellar.expert/explorer/testnet/tx/9789094c217e84c3aeb28836751057e77f98bc36a7056af1fd72b3fc445dd532">Payout tx</a> · <a href="https://github.com/jfacundoayala/brasa">Repo</a></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://jfacundoayala.github.io/depovuelve/"><img src="assets/depovuelve.jpg" width="100%" alt="DepoVuelve live app"></a>
      <h4>🔑 DepoVuelve</h4>
      <sub>Rent deposit in USDC for Costa Rica; returns to the tenant by default. Pura Vida Bootcamp, week 4.</sub><br>
      <sub><a href="https://jfacundoayala.github.io/depovuelve/">App</a> · <a href="https://stellar.expert/explorer/testnet/contract/CDKIJEGTDWCPPVT5MQDAUTXELG2B3BTVOYCG3T7D3EQ2VTTJFJXYEWHP">Contract</a> · <a href="https://github.com/jfacundoayala/depovuelve">Repo</a></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://galcoa-stellar.vercel.app/"><img src="assets/galcoa.jpg" width="100%" alt="GALCOA+ live app"></a>
      <h4>📦 GALCOA+ on Stellar</h4>
      <sub>Team project (Código Cordillera). A delivery note that is paid only while the delivery batch is verified and valid.</sub><br>
      <sub><a href="https://galcoa-stellar.vercel.app/">App</a> · <a href="https://stellar.expert/explorer/testnet/contract/CCNUNX6W7MPIPABZQOWOCBF46G4HDWQT6YW3OPKNT7ZGRA5MZKTRK5JV">Contract</a> · <a href="https://github.com/GALCOA-Stellar/galcoa-stellar">Repo</a></sub>
    </td>
  </tr>
</table>

<details>
  <summary><b>🧪 Bootcamp builds</b></summary>

| Project | What it is | Links |
|---|---|---|
| ☕ **Boleto Lleno** | A coffee-picking voucher that can only be issued if its money is already set aside (Costa Rica). My first Soroban contract. Pura Vida Bootcamp, week 2 task, with CI tests. | [App](https://jfacundoayala.github.io/boleto-lleno/) · [Repo](https://github.com/jfacundoayala/boleto-lleno) |
| 🚀 **Lumen Rocket** | On-chain crash mini-game: the explosion point is drawn by the contract when you sign, per-type TTL handling, Stellar Wallets Kit. Pura Vida Bootcamp, week 3 task. | [App](https://jfacundoayala.github.io/lumen-rocket/) · [Repo](https://github.com/jfacundoayala/lumen-rocket) |
| 🧉 **Mate Stellar** | Send a "mate" in XLM or USDC on Testnet. Pura Vida Bootcamp, week 1 task. | [Repo](https://github.com/jfacundoayala/Pura-Vida-Bootcamp-1/tree/feature/juan-facundo-ayala/juan-facundo-ayala) |

</details>

## 🔍 How I work

```
📚 Real problem + law + sources → 📝 Spec → 🤖 Build with Claude Code → 🧪 Tests
   → ⛓️ Testnet transactions → ✅ Verified build → 📄 README with every proof linked
```

- Numbers in my READMEs link to their source, and on-chain claims link to the transaction on stellar.expert
- Contracts are designed so **no one can lock the money by staying silent**: each state has a default exit
- Independent reviews before shipping (Stellar Raven, Devin, code review), e.g. [Fidedigno's review log](https://github.com/jfacundoayala/fidedigno/blob/main/docs/auditorias.md)

## 🛠️ Tools

<p align="center">
  <img src="https://img.shields.io/badge/Stellar-0F0F0F?style=for-the-badge&logo=stellar&logoColor=white" alt="Stellar">
  <img src="https://img.shields.io/badge/Soroban-FDDA24?style=for-the-badge&logoColor=black" alt="Soroban">
  <img src="https://img.shields.io/badge/Rust-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Stellar_Wallets_Kit-111827?style=for-the-badge&logoColor=white" alt="Stellar Wallets Kit">
  <img src="https://img.shields.io/badge/Stellar_Raven-FDDA24?style=for-the-badge&logoColor=black" alt="Stellar Raven">
  <img src="https://img.shields.io/badge/Devin-0EA5E9?style=for-the-badge&logoColor=white" alt="Devin">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code">
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,supabase,vercel,git,github,githubactions&theme=dark" alt="React, Next.js, Tailwind, Supabase, Vercel, Git, GitHub, GitHub Actions">
</p>

## 🏆 Hackathons & programs

| Event | Project | Result / scope |
|---|---|---|
| ⛰️ **Código Cordillera** · Scale track (Stellar) | [GALCOA+ on Stellar](https://github.com/GALCOA-Stellar/galcoa-stellar) | Registry + escrow contracts, real-model agents and WASM verification shipped during the event |
| 🇵🇪 **Stellar Codember Perú 2026** | [Fidedigno](https://github.com/jfacundoayala/fidedigno) | Verified Build contract, 3 complete cases on Testnet |
| 🎨 **Hackathon Sin Coordenada · FLAT 2026** (BAF × Stellar) | [UMBRAL](https://github.com/jfacundoayala/UMBRAL) | 2 Soroban contracts verifiable with SEP-58 |
| 🛰️ **Hackathon Argentina Space 2026** | [brasa](https://github.com/jfacundoayala/brasa) | End-to-end NASA → Soroban → USDC payout on Testnet |
| 🌴 **Pura Vida Bootcamp** (Stellar) | [Mate Stellar](https://github.com/jfacundoayala/Pura-Vida-Bootcamp-1/tree/feature/juan-facundo-ayala/juan-facundo-ayala) · [Boleto Lleno](https://github.com/jfacundoayala/boleto-lleno) · [Lumen Rocket](https://github.com/jfacundoayala/lumen-rocket) · [DepoVuelve](https://github.com/jfacundoayala/depovuelve) | One task per week: W1 first payment · W2 first contract · W3 TTL & wallets · W4 money inside the idea |
| 🥉 **Ideathon NEA TECH 2026** · Hedera track | GALCOA+ (team) | **3rd place** |
| 🚀 **NASA Space Apps Challenge 2026** · Dancing with the SARs | [BAQUI](https://baqui-nasa.vercel.app) (team) | NISAR radar over 1,201.7 km of rural roads in Chaco |

## 📚 Learning

- **Cryptotribe** · Boostribe (2022): blockchain fundamentals, wallets and safe operation, Ethereum and smart contracts, DeFi, asset tokenization
- **Pura Vida Bootcamp** · Stellar development, from first payment to Soroban contracts

---

<p align="center">
  <a href="https://www.linkedin.com/in/jfacundoayala/"><img src="https://img.shields.io/badge/Let's_connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"></a>
  <br><sub>Spanish: native · English: advanced</sub>
</p>
