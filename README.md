<div align="center">

# 💝 Charity Donation System

### Transparent giving on the blockchain.

A **Solidity** smart contract where anyone can launch a charity event with a funding goal and collect ETH donations. Every donation is public and auditable on-chain, and organisers withdraw only after the goal is reached.

![Solidity](https://img.shields.io/badge/Solidity-^0.8.0-363636?logo=solidity&logoColor=white)
![Truffle](https://img.shields.io/badge/Truffle-framework-5E464D)
![Ethereum](https://img.shields.io/badge/Ethereum-smart%20contract-3C3C3D?logo=ethereum&logoColor=white)

</div>

---

## ✨ Contract features (`CharityPlatform.sol`)

| Function | What it does |
|---|---|
| `createCharityEvent(name, description, goal)` | Starts a new campaign with you as organiser |
| `donateToCharity(eventId)` | Sends ETH to a campaign (`payable`) |
| `getCharityEvents()` | Lists every campaign with its progress |
| `withdrawFunds(eventId)` | Lets the organiser withdraw once the campaign is completed |

**Events:** `CharityEventCreated` and `DonationMade` make every action traceable on-chain.

## 🚀 Run it

```bash
npm install -g truffle
truffle compile
truffle migrate --network development   # e.g. with Ganache running locally
truffle console                          # interact with CharityPlatform
```