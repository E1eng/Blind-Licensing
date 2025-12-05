# High-Value IP "Blind" Licensing Agreement
**Confidential Commercial Rights on Story Protocol using Zama fhEVM**

## Overview
This use case demonstrates a privacy-preserving licensing mechanism for high-value Intellectual Property (IP).

* **The Scenario:** A famous digital artist (Alice) has registered a valuable piece of IP on **Story Protocol**. A large media company (Bob Corp) wants to acquire an exclusive commercial license.
* **The Problem:** Both parties want the transaction recorded on-chain for legal proof, but **neither wants the exact price of the deal revealed** to the public market or competitors.

---

## 🎭 The Actors

| Actor | Role | Description |
| :--- | :--- | :--- |
| **Creator (Alice)** | Seller | Owner of the registered IP Asset on Story Protocol. |
| **Licensee (Bob Corp)** | Buyer | The entity wishing to buy rights securely. |
| **Story Protocol L1** | Ledger | The public blockchain storing IP ownership and license provenance. |
| **Zama fhEVM** | Processor | The confidential smart contract environment that processes encrypted data. |

---

## 🔄 Process Flow Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Alice as Alice (Creator)
    participant Bob as Bob Corp (Buyer)
    participant Contract as Story Protocol Contract
    participant fhEVM as Zama fhEVM

    Note over Alice, Contract: Step 1: Setup
    Alice->>Alice: Encrypt Minimum Price ($500k)
    Alice->>Contract: Deploy Contract with Encrypted_Min_Price

    Note over Bob, Contract: Step 2: Confidential Offer
    Bob->>Bob: Encrypt Offer ($550k) + Tokens
    Bob->>Contract: Send Encrypted_Offer & Encrypted Tokens

    Note over Contract, fhEVM: Step 3: Blind Computation
    Contract->>fhEVM: Compare(Encrypted_Offer >= Encrypted_Min)
    fhEVM-->>Contract: Return Encrypted_Result (TRUE)

    Note over Contract, Bob: Step 4: Settlement
    alt Result is TRUE
        Contract->>Bob: Mint & Transfer License NFT
        Contract->>Alice: Transfer Encrypted Funds
    else Result is FALSE
        Contract->>Bob: Revert & Refund Encrypted Tokens
    end
