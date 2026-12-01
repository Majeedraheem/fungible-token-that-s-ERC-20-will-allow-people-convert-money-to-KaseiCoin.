# KaseiCoin | ERC-20 Crowdsale Prototype

How can a smart contract accept test ether and issue a token in the same transaction? I built a Solidity prototype that deploys a mintable ERC-20 token and a crowdsale. In a fresh local test, spending **2 test ETH** minted **2 KAI** and forwarded the ether to the configured wallet.

## What I built

| Component | Purpose |
| --- | --- |
| [KaseiCoin token](Starter_Code/KaseiCoin.sol) | Defines the mintable ERC-20 token with 18 decimals. |
| [Crowdsale and deployer](Starter_Code/KaseiCoinCrowdsale.sol) | Creates both contracts, grants the sale minting permission, and handles the purchase and ether forwarding through OpenZeppelin. |
| [Original separate deployer file](Starter_Code/KaseiCoinDeployer.sol) | Contains the same crowdsale and deployer definitions. Use either source tab to select the deployer in Remix. |

## What I found

The token starts with zero supply. At the configured exchange rate, the local purchase credited the buyer, increased total supply and the recorded ether raised, and transferred the test ether to the beneficiary wallet.

### Compile the contracts

![Original Remix crowdsale compilation](Images/KaseiCoinCrowdsaleContractCompiled.png)

### Deploy the token and sale

![Original Remix and MetaMask deployment confirmation screen](Images/Deployer_Initlized_confirmed.png)

### Submit a test purchase

![Original MetaMask BuyTokens confirmation screen on devNetwork](Images/token_buy_confirmation.png)

The screenshots show the original demo workflow. The 2 ETH result above comes from a separate local rerun.

## How I verified it

Compiled the Solidity sources with **Solidity 0.5.17** and **OpenZeppelin 2.5.0**, then deployed to a fresh in-memory Ganache chain. Checked zero initial supply, the transfer of minting rights from deployer to sale, the buyer’s token balance, total supply, `weiRaised`, and the beneficiary wallet’s ether increase.

To reproduce the flow, open the token and crowdsale source files in Remix, select Solidity 0.5.17, and deploy `KaseiCoinCrowdsaleDeployer` with a local test wallet. Use its returned sale and token addresses to call `buyTokens` with test ether and inspect the balances and `weiRaised`.

## What action it supports

Use the prototype to demonstrate how a purchase mints tokens, how the deployer hands off minting permissions, and where payment goes. The implemented sale uses a fixed rate and has no cap, sale window, or refund flow. Verification covered local development behavior.

[Browse all original demo screenshots](Images/) · [Original assignment write-up](https://github.com/Majeedraheem/fungible-token-that-s-ERC-20-will-allow-people-convert-money-to-KaseiCoin./blob/0c5693debff6088c02db07f890672ca65dc746f3/README.md)
