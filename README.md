# Chain of Title

**Chain of Title is software for *Proof of Origin*, combining provenance tagging for creative works, signed labels on AI outputs and royalties that smart contracts pay automatically.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In development

> This showcase repository describes the project and how it is built, although its source code is not included here.

---

## What it is

Generative AI is trained on, and produces work derived from, creative work whose owners are rarely asked and rarely paid. Lawsuits move slowly and case by case, while the field still lacks a shared record of who made what, on what terms, or what an AI system actually used.

Chain of Title turns *Proof of Origin: A Blockchain Framework for Automated Copyright Enforcement in the Generative AI Era*, a paper by Adam Hatefi that proposes a fix built on three pillars, into working software. Owrang Solutions, the software division of Owrang Company, lists the project as *Copyright enforcement for generative-AI training*.

| Pillar | What the software provides |
|---|---|
| **1 · Provenance tagging** | The software fingerprints each work, registers it with the owner's terms and embeds identifiers in the file (metadata, C2PA, watermarks), recovering them when metadata is stripped. It also keeps tamper-evident logs of scraping and records a chain of title that shows who owns a work and on what signed basis. |
| **2 · AI-output labeling** | Every AI output receives a signed label (a W3C Verifiable Credential) at the moment it is generated. The labels are anchored on-chain in batches, disclose each output's lineage with its method and uncertainty, and can be checked by any platform. |
| **3 · Automatic royalties** | Each AI operator funds its own escrow, in which royalties accrue in the same transaction that anchors the operator's labels. After a window in which payments can be challenged, the royalties are paid directly to rights holders' wallets and split among co-owners. |

## How it works

```mermaid
flowchart LR
  RH["Rights holder<br/>fingerprints a work,<br/>registers it with terms"] --> SC
  OP["AI operator<br/>accepts compatible works<br/>when it collects them"] --> SC
  OP --> LB["Signs a label<br/>on every output"]
  LB --> SC[("Shared, ownerless<br/>smart contracts")]
  SC --> ES["Royalties accrue in<br/>the operator's own escrow"]
  ES --> PAY["Paid directly to<br/>rights holders' wallets,<br/>split among co-owners"]
  V["Anyone<br/>platforms, regulators,<br/>auditors"] -. "verify" .-> SC
```

1. The rights holder fingerprints a work, registers it with its terms (what is permitted, and at what price), embeds the reference in the file and publishes it.
2. The AI operator's collection software looks the work up and compares its terms with the operator's own policy, accepting compatible works automatically and excluding the rest; each acceptance forms the license.
3. When the model generates output, the operator signs a label for each output and anchors batches of them on-chain in the same transaction that accrues the royalties owed.
4. After the challenge window, automated keepers pay each rights holder directly from the operator's escrow.
5. Disputes go up a ladder that the parties agree to in advance, starting with on-chain checks of the operator's own records, moving to a deterministic rulebook and ending with people.

Each side can deploy its half on its own, without asking the other side for permission. The system does not require any third party, although a nonprofit market operator or a regulator can be added later as a configuration without re-registering any work.

## What it is not

- Chain of Title is not a law, because software cannot create the paper's legal mandates or penalties. By default, the obligation to pay comes from a standard license that the rights holder offers and the operator accepts on-chain, while a dormant statutory mode switches on only if an authority sets a rate schedule.
- It does not act as a bank or hold anyone's money at any point: payments go straight from each operator's escrow to rights holders, in an existing regulated stablecoin.
- Its contracts do not send any fee to the project, so it does not act as a middleman either.
- It is not a judge, since questions of title, infringement and fair use remain with the people and institutions that the parties choose.

## Built with

| Layer | Tools |
|---|---|
| Smart contracts | Solidity, built and tested with Foundry, with invariant testing, Halmos symbolic checks, mutation testing that plants bugs for the test suites to catch, and the Slither, Aderyn and Mythril analyzers |
| Chain and settlement | Arbitrum One, settling in USDC |
| Standards | W3C Verifiable Credentials 2.0, C2PA content credentials, EIP-712 signatures, Sign-In with Ethereum |
| Libraries and services | TypeScript (pnpm and Turborepo) and Python |
| Tools for people | The configurator, a static web app for non-technical rights holders and operators that runs without a backend and does not hold any keys |
| Research | The pilot harness and a non-blockchain comparison system, which produce the measurements the paper calls for before any legal mandate |

## How it is built

- The project combines an open core with licensed operator software: the contracts, formats, settlement and dispute libraries, and the tools for rights holders, regulators and auditors form an open core under Apache-2.0, while the software that AI operators run is licensed separately.
- Work proceeds specification first, with a full design specification that traces every requirement back to the paper and shared test vectors that pin down each format.
- Personal data stays off the chain: identities are pseudonymous, with the salts that link them kept off-chain, where they can be deleted.

## Where it stands (December 2026)

Chain of Title is in development, with its core smart contracts and their test suites now being built. The software is not yet ready to handle real funds.

---

### About this repository

This repository does not contain any of the project's source code.
Copyright © 2026 Adam Hatefi. All rights reserved.
Questions about the project can be sent through the contact page at [owrang.io/contact](https://owrang.io/contact/).
