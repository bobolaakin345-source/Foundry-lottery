# 🎰 Foundry Lottery

A decentralised lottery smart contract built with **Solidity** and **Foundry**, using **Chainlink VRF** for verifiable random winner selection and **Chainlink Automation** to help trigger the lottery process.

## 📌 Project Overview

This project explores how to build a decentralised lottery system on Ethereum.

Participants can enter the lottery, and a winner is selected using verifiable randomness rather than relying on a developer to choose the winner.

## ⚙️ Technologies Used

- Solidity
- Foundry
- Chainlink VRF
- Chainlink Automation
- Ethereum

## 🔑 Core Features

- Lottery participation through a smart contract.
- Verifiable random winner selection using Chainlink VRF.
- Automated lottery upkeep using Chainlink Automation.
- Winner selection and prize distribution.

## 📂 Main Smart Contract Functions

The lottery contract includes functions such as:

- `enterRaffle()` – Allows participants to enter the lottery.
- `checkUpkeep()` – Checks whether the lottery is ready for execution.
- `performUpkeep()` – Performs the lottery upkeep process.
- `fulfillRandomWords()` – Handles the random number returned by Chainlink VRF.

## 🧪 Getting Started

Clone the repository:

```bash
git clone https://github.com/bobolaakin345-source/Foundry-lottery.git
```

Enter the project directory:

```bash
cd Foundry-lottery
```

Build the project:

```bash
forge build
```

Run the tests:

```bash
forge test -vvv
```

## 📚 What I'm Learning

Through this project, I'm improving my understanding of:

- Smart contract development with Solidity.
- Testing and debugging with Foundry.
- Verifiable randomness.
- Chainlink VRF and Automation.
- Decentralised application development.

## 👨‍💻 Author

**AkinOnChain**

Smart Contract Developer in Training | Solidity | Foundry | Web3

GitHub: [@bobolaakin345-source](https://github.com/bobolaakin345-source)

---

*Learning, building and growing in Web3, one smart contract at a time.* 🚀

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
