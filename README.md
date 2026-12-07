<img width="100%" src="assets/header.svg" alt="Juan Facundo Ayala · Stellar + Soroban builder · Code + Law + Traceability">

<h3 align="center">I build Stellar contracts where the money follows the rule,<br>and every claim links to a public transaction.</h3>

<p align="center">
  <sub><b>8 Stellar builds</b> · <b>6 hackathons &amp; ideathons in 2 months</b> · 🥉 <b>3rd place at NEA TECH</b></sub><br>
  <a href="https://www.linkedin.com/in/jfacundoayala/">LinkedIn</a> · <a href="https://www.instagram.com/jfacundoayala">Instagram</a> · <a href="https://github.com/jfacundoayala?tab=repositories">All repos</a>
</p>

## 01 · Who I am

Builder from **Resistencia, Chaco, Argentina**. I build software by **directing Claude Code**: I define the problem, research the real-world rules behind it, review every change and verify it on-chain before calling it done.

I focus on **Stellar and Soroban** because they let me write the rule that protects people into a contract that nobody can quietly change. Before writing code I study the law and the money flow of the problem (rent deposits, donations, artist payments), and every project ships with its **sources, its Testnet transactions and its tests**. My background is **traceability**: being able to follow the full history of every piece of data and every payment (where it came from, who recorded it, what changed and when) so that anyone can check it without trusting me.

## 02 · Problems I turn into contract rules

| The problem | The rule written in the contract | Where |
|---|---|---|
| A tenant leaves and waits on the landlord's goodwill to get the deposit back | If nobody proves a claim in time, the deposit **returns to the tenant on its own** | [Fidedigno](https://github.com/jfacundoayala/fidedigno) (Peru) · [DepoVuelve](https://github.com/jfacundoayala/depovuelve) (Costa Rica) |
| Fire donations arrive late and nobody sees where they went | When **two NASA satellites** confirm the same fire, USDC goes to the fire station and affected families. No withdraw function | [brasa](https://github.com/jfacundoayala/brasa) |
| Artists are rarely paid when people visit their work | Each 5 USDC footprint is **split in the same payment** between artist, institution and UMBRAL | [UMBRAL](https://github.com/jfacundoayala/UMBRAL) |
| A distributor gets paid against a paper delivery note | The escrow pays **only while the delivery batch is registered and still valid** | [GALCOA+](https://github.com/GALCOA-Stellar/galcoa-stellar) |

And the code on the network can be checked too: GitHub-attested builds (SEP-55) in Fidedigno, byte-for-byte reproducible builds (SEP-58, Stellar's new standard) in UMBRAL.

## 03 · Shipped

<table>
  <tr>
    <td width="50%" valign="top">
      <b>BAQUI</b> · <sub>NASA Space Apps 2026 · Dancing with the SARs</sub><br><br>
      <a href="https://baqui-nasa.vercel.app"><img src="assets/baqui.jpg" width="100%" alt="BAQUI live app"></a>
      <p><b>Is the rural road passable after the rain?</b> BAQUI reads NASA-ISRO's <b>NISAR radar</b>, which sees through clouds, and answers segment by segment, so rescue teams and NGOs don't dispatch blind.</p>
      <p>Real measurement over <b>1,201.7 km</b> of dirt roads in Chaco: +1.35 dB of echo on the roads after the rain, confirmed by IMERG, SMAP, OPERA and Sentinel-1. Team project; I built most of the web app with Claude Code (32 of 35 commits).</p>
      <sub>NISAR · React · OpenStreetMap</sub><br>
      <a href="https://baqui-nasa.vercel.app">Live app</a> · <a href="https://github.com/thomasskarp/baqui-space-app">Repo</a>
    </td>
    <td width="50%" valign="top">
      <b>Fidedigno</b> · <sub>Stellar Codember Perú 2026 · Verified Build</sub><br><br>
      <a href="https://fidedigno-codember.vercel.app"><img src="assets/fidedigno.jpg" width="100%" alt="Fidedigno live app"></a>
      <p>Rent deposit in soles on Stellar. Claims need proof (SHA-256 of the evidence), an arbiter can rule, and <b>every state has a default exit</b>: if nobody acts, the money goes back to the tenant.</p>
      <p>3 full cases on Testnet: arbitration award, automatic 100% refund by a third party, and a signed settlement.</p>
      <sub>Soroban · Rust · designed with Stellar Raven</sub><br>
      <a href="https://fidedigno-codember.vercel.app">Live app</a> · <a href="https://stellar.expert/explorer/testnet/contract/CCYHYD6MZ52SONJJWAAXZGETMHC3JQVPEXAQDT6JCQCQMQJLBWURKIFC">Contract</a> · <a href="https://github.com/jfacundoayala/fidedigno">Repo</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>UMBRAL</b> · <sub>Hackathon Sin Coordenada · FLAT 2026 (BAF × Stellar)</sub><br><br>
      <a href="https://umbralmuseo.vercel.app"><img src="assets/umbral.jpg" width="100%" alt="UMBRAL live app"></a>
      <p>The museum that pays its artists. Entry is free; each 5 USDC "footprint" is <b>split in the same payment</b> between artist, institution and UMBRAL. Visitors get an "Estuve ahí" coin.</p>
      <p>2 Soroban contracts, both reproducible byte for byte (SEP-58) with public build runs.</p>
      <sub>Soroban · React · USDC</sub><br>
      <a href="https://umbralmuseo.vercel.app">Live app</a> · <a href="https://umbralmuseo.vercel.app/recorrido">2-min walkthrough</a> · <a href="https://github.com/jfacundoayala/UMBRAL">Repo</a>
    </td>
    <td width="50%" valign="top">
      <b>brasa</b> · <sub>Hackathon Argentina Space 2026</sub><br><br>
      <a href="https://brasafund.vercel.app"><img src="assets/brasa.jpg" width="100%" alt="brasa live app"></a>
      <p>When <b>two NASA satellites</b> confirm the same fire, a Soroban contract pays USDC to the assigned fire station and to relief groups, in one transaction. No withdraw function: nobody can take the fund, not even the team.</p>
      <p>Six filters against false fires: on 2012–2025 Salta data they cut payable days from 1,088 to 110. 35 contract tests and 71 oracle tests.</p>
      <sub>Soroban · USDC · NASA FIRMS</sub><br>
      <a href="https://brasafund.vercel.app">Live app</a> · <a href="https://stellar.expert/explorer/testnet/tx/9789094c217e84c3aeb28836751057e77f98bc36a7056af1fd72b3fc445dd532">End-to-end payout</a> · <a href="https://github.com/jfacundoayala/brasa">Repo</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>DepoVuelve</b> · <sub>Pura Vida Bootcamp · week 4 task</sub><br><br>
      <a href="https://jfacundoayala.github.io/depovuelve/"><img src="assets/depovuelve.jpg" width="100%" alt="DepoVuelve live app"></a>
      <p>Rent deposit in USDC for <b>Costa Rica</b>. The money sits in the contract, not with the landlord or the agency, and leaves only by the rules everyone signed: if nobody acts, it <b>returns to the tenant by default</b>. Includes an rDEPO receipt token.</p>
      <sub>Soroban · USDC</sub><br>
      <a href="https://jfacundoayala.github.io/depovuelve/">Live app</a> · <a href="https://stellar.expert/explorer/testnet/contract/CDKIJEGTDWCPPVT5MQDAUTXELG2B3BTVOYCG3T7D3EQ2VTTJFJXYEWHP">Contract</a> · <a href="https://github.com/jfacundoayala/depovuelve">Repo</a>
    </td>
    <td width="50%" valign="top">
      <b>GALCOA+ on Stellar</b> · <sub>Código Cordillera · Scale track · team</sub><br><br>
      <a href="https://galcoa-stellar.vercel.app/"><img src="assets/galcoa.jpg" width="100%" alt="GALCOA+ live app"></a>
      <p><sub><b>What it is:</b> for distributors, a delivery note that gets paid only when the delivery is verified. Coded rules check each delivery <i>before</i> it is anchored (green, yellow or red); AI agents can propose or stop, never decide; only a 32-byte hash goes on-chain. A Soroban <b>registry</b> needs two different approvers and an <b>escrow</b> pays only if the batch is still valid.</sub></p>
      <p><sub><b>Work done during the event:</b> escrow v4 deployed (one delivery backs one payment), agents tested with real models and fallback, per-field provenance, prompt-injection defense, photo and voice evidence, confirmation by WhatsApp link without a wallet, and CI that checks the deployed WASM matches the repo. 396 tests.</sub></p>
      <sub><a href="https://galcoa-stellar.vercel.app/">Live app</a> · <a href="https://galcoa-stellar.vercel.app/verificar">Verifier</a> · <a href="https://stellar.expert/explorer/testnet/contract/CCNUNX6W7MPIPABZQOWOCBF46G4HDWQT6YW3OPKNT7ZGRA5MZKTRK5JV">Contract</a> · <a href="https://github.com/GALCOA-Stellar/galcoa-stellar">Repo</a></sub>
    </td>
  </tr>
</table>

<details>
  <summary><b>Smaller Stellar builds (Pura Vida Bootcamp)</b></summary>

| Project | What it is | Links |
|---|---|---|
| **Mate Stellar** | Send a "mate" in XLM or USDC on Testnet. Week 1 task. | [Repo](https://github.com/jfacundoayala/Pura-Vida-Bootcamp-1/tree/feature/juan-facundo-ayala/juan-facundo-ayala) |
| **Boleto Lleno** | A coffee-picking voucher that can only be issued if its money is already set aside (Costa Rica). My first Soroban contract. Week 2 task, with CI tests. | [App](https://jfacundoayala.github.io/boleto-lleno/) · [Repo](https://github.com/jfacundoayala/boleto-lleno) |
| **Lumen Rocket** | On-chain crash mini-game: the explosion point is drawn by the contract when you sign, per-type TTL handling, Stellar Wallets Kit. Week 3 task. | [App](https://jfacundoayala.github.io/lumen-rocket/) · [Repo](https://github.com/jfacundoayala/lumen-rocket) |

</details>

## 04 · How I work

1. **Read the problem like a case file.** The law, the people involved and who holds the money. Every number gets a source.
2. **Write the rule first.** A short spec says what the contract must allow, forbid, and do when someone stays silent.
3. **Build with Claude Code, review every change.** Tests for each rule, independent reviews before shipping (Stellar Raven, Devin, code review), e.g. [Fidedigno's review log](https://github.com/jfacundoayala/fidedigno/blob/main/docs/auditorias.md).
4. **Prove it on Testnet.** Real transactions on stellar.expert and a verifiable build.
5. **Leave the trail in the README.** Numbers link to their source; on-chain claims link to the transaction.

The design rule I always keep: **no one can lock the money by staying silent.** Every state has a default exit.

## 05 · Where I competed

| Event | Project | Result / scope |
|---|---|---|
| **Código Cordillera** · Scale track (Stellar) | [GALCOA+ on Stellar](https://github.com/GALCOA-Stellar/galcoa-stellar) | Registry + escrow contracts, real-model agents and WASM verification shipped during the event |
| **Stellar Codember Perú 2026** | [Fidedigno](https://github.com/jfacundoayala/fidedigno) | Verified Build contract, 3 complete cases on Testnet |
| **Hackathon Sin Coordenada · FLAT 2026** (BAF × Stellar) | [UMBRAL](https://github.com/jfacundoayala/UMBRAL) | 2 Soroban contracts verifiable with SEP-58 |
| **Hackathon Argentina Space 2026** | [brasa](https://github.com/jfacundoayala/brasa) | End-to-end NASA → Soroban → USDC payout on Testnet |
| **Pura Vida Bootcamp** (Stellar) | [Mate Stellar](https://github.com/jfacundoayala/Pura-Vida-Bootcamp-1/tree/feature/juan-facundo-ayala/juan-facundo-ayala) · [Boleto Lleno](https://github.com/jfacundoayala/boleto-lleno) · [Lumen Rocket](https://github.com/jfacundoayala/lumen-rocket) · [DepoVuelve](https://github.com/jfacundoayala/depovuelve) | One task per week: W1 first payment · W2 first contract · W3 TTL & wallets · W4 money inside the idea |
| 🥉 **Ideathon NEA TECH 2026** · Hedera track | GALCOA+ (team) | **3rd place** |
| **NASA Space Apps Challenge 2026** · Dancing with the SARs | [BAQUI](https://baqui-nasa.vercel.app) (team) | NISAR radar over 1,201.7 km of rural roads in Chaco |

## 06 · Toolbox

**On-chain:** Stellar · Soroban (Rust) · Stellar SDK · Stellar Wallets Kit · Freighter · USDC on Testnet<br>
**Apps:** React · Next.js · Tailwind · Supabase · Vercel · GitHub Actions<br>
**How I build:** Claude Code, with Stellar Raven and Devin for independent reviews

## 07 · Still learning

- **Cryptotribe** · Boostribe (2022): blockchain fundamentals, wallets and safe operation, Ethereum and smart contracts, DeFi, asset tokenization
- **Pura Vida Bootcamp** · Stellar development, from first payment to Soroban contracts

---

<p align="center"><sub>Resistencia, Chaco, Argentina · Spanish (native) · English (advanced)<br>Every claim on this page has a link you can check.</sub></p>
