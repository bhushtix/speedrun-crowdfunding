# Speedrun Ethereum: Crowdfunding

A crowdfunding smart contract with a deadline, a funding threshold, refunds and a guard against reuse once the funds have been paid out. Built for the [Speedrun Ethereum](https://speedrunethereum.com) crowdfunding challenge with Solidity, Hardhat and Scaffold-ETH 2, and deployed on the Sepolia testnet.

## Live links

- App: <https://speedruneth2.vercel.app>
- CrowdFund contract (Sepolia, verified): <https://sepolia.etherscan.io/address/0x782bf0db1a2fc41715a5b16b8ac5648a0fec02df>
- FundingRecipient contract (Sepolia): <https://sepolia.etherscan.io/address/0xe9fb93d8f15f9601ec1161b7ee9978155a0593b5>

## How it works

- `contribute()` is payable. It adds the sent ETH to the sender's entry in `balances` and emits a `Contribution` event. A plain ETH transfer to the contract goes through `receive()`, which calls `contribute()`.
- `deadline` is set when the contract is deployed, and `threshold` is 1 ETH. `timeLeft()` returns the seconds remaining, and 0 once time is up.
- `execute()` can be called by anyone after the deadline, otherwise it reverts with `TooEarly`. If the contract holds at least the threshold, it sends everything to `FundingRecipient` through `complete()`. If not, it sets `openToWithdraw` so contributors can get their ETH back.
- `withdraw()` refunds the caller's balance when withdrawals are open. It zeroes the balance before sending the ETH, and it reverts with `WithdrawTransferFailed` if the transfer fails.
- A `notCompleted` modifier guards `execute`, `contribute` and `withdraw`. Once the funds have gone to the recipient, all three revert.
- Errors are custom errors instead of revert strings.

## Tech

Solidity 0.8.20, Hardhat, Scaffold-ETH 2 (Next.js, wagmi, RainbowKit), Sepolia, Vercel.

## Run it locally

```
yarn install
yarn chain
yarn deploy
yarn start
```

Run the tests with `yarn test`.

## What I learned

- Update your own state before sending ETH out, so a re-entrant call can't withdraw twice.
- A modifier is a reusable guard, and it keeps a rule in one place instead of copying it into every function.
- Deploying took more work than writing the contract: a Vercel build error needed extra packages, and Etherscan verification timed out before it succeeded.

## Credits

Based on [Scaffold-ETH 2](https://github.com/scaffold-eth/scaffold-eth-2) and the [Speedrun Ethereum](https://speedrunethereum.com) challenges.
