# FUN TOKEN

<p>FUN TOKEN (<strong>FUN</strong>) is an ERC-20 token deployed on Ethereum’s <strong>Sepolia test network</strong>.

<img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" /><img width="125" height="125" alt="54 0KB FUN token image" src="https://github.com/user-attachments/assets/0f05eb1f-8ab6-41dd-bb78-a7c0496f215e" />


This wiki is the starting point for understanding FUN and organizing the project’s technical references.


_These objectives give FUN a continuing technical role beyond deployment: a consistent asset for testing how application behavior, account execution, and token accounting work together a test and reference asset within BlackVault. It provides a practical starting point for exploring how tokens appear in wallets, how transfers work, and how contract interactions are recorded on Sepolia._

## Explore FUN

| **Learn**                                   | **Experiment**                              | **Build**                                 |
| ------------------------------------------- | ------------------------------------------- | ----------------------------------------- |
| Understand the token’s purpose and network. | Explore wallet balances and test transfers. | Work with project code and documentation. |
| Review basic ERC-20 concepts.               | Follow transaction results on Sepolia.      | Record changes and observations.          |

### A practical testing path

1. **Prepare your wallet.** Select Sepolia and have Sepolia ETH available for transaction fees.
2. **Identify FUN.** Use the project’s confirmed token contract address when adding the token to your wallet.
3. **Explore a transfer.** With FUN available in the sending wallet, send a test amount and review the resulting transaction and balances.
4. **Document the result.** Keep the transaction reference, expected behavior, and observations together.


BlackVault Public Network · Ethereum Sepolia · FUN</strong></p><h3>A test token for exploring how BlackVault’s next features will work.</h3>

It provides a working token for exploring wallet interactions, testing application features, and understanding how token activity appears on the blockchain.</p><h2>What is FUN used for?</h2><p>FUN provides a practical asset for testing the actions people use when interacting with tokens: viewing a balance, receiving tokens, making transfers, and following transaction results.</p><p>Because these interactions happen on Sepolia, FUN supports a dedicated environment for experimentation and development. It gives BlackVault a way to explore ideas, observe their behavior, and refine the experience through hands-on testing.</p>

<h2>A continuing development role</h2><p>FUN’s usefulness extends beyond its initial deployment. A consistent test asset can support repeated testing, clearer demonstrations, and comparisons between versions of an application.</p><p>As these proposed uses take shape, this wiki will explain the available experiences and how users can participate.</p>

BlackVault Public Network · ERC-20 · Ethereum Sepolia</strong></p><p>FUN TOKEN (<strong>FUN</strong>) is BlackVault’s deployed ERC-20 testnet asset. Its purpose is to provide a working contract for examining token accounting, transaction execution, and the interaction between blockchain accounts and application interfaces.</p><p>The Sepolia deployment gives this work an observable foundation: contract calls, transaction receipts, event logs, and token balances that can be inspected throughout development.</p><hr><h2>The Sepolia experience</h2><p>Interacting with FUN involves executing contract operations on a public Ethereum test network. Transactions are processed by the network, included in blocks, and recorded against Sepolia’s own blockchain state. Sepolia ETH supplies the native asset used for transaction fees. <a href="https://ethereum.org/developers/docs/networks/">Ethereum network documentation</a></p><p>For a participant, this means working through the complete transaction lifecycle: preparing an action, authorizing its execution, observing confirmation, and checking the resulting contract state. 

For an application developer, it provides a way to evaluate whether the interface accurately represents what happened on the blockchain.</p><p>A balance query can be performed through an RPC call such as <code inline="">eth_call</code>. A transfer or approval requires a transaction to persist its changes on the network. These operations exercise different parts of a wallet integration. <a href="https://ethereum.org/developers/docs/apis/json-rpc/#eth_call">Ethereum JSON-RPC documentation</a>, <a href="https://ethereum.org/developers/docs/transactions/">Ethereum transaction documentation</a></p><h2>Token accounting and contract identity</h2><p>The ERC-20 model organizes token activity around balances, supply, and spending allowances.</p>



## Project context

| BlackVault project            | Role                                      |
| ----------------------------- | ----------------------------------------- |
| **FUN TOKEN · FUN**           | Sepolia token testing and reference work. |
| **Vault Coin · VLT**          | BlackVault’s Ethereum mainnet token.      |
| **SafeVault**                 | BlackVault’s wallet interface project.    |
| **BlackVault Public Network** | The broader project framework.            |


/-----------------------------------------------------------------------------------------------------------------------------------------------------


The following structure provides a path for expanding this wiki:

| Suggested page        | What it should contain                                              |
| --------------------- | ------------------------------------------------------------------- |
| **Getting Started**   | Sepolia setup, wallet preparation, and first steps.                 |
| **Token Reference**   | Confirmed contract address, token properties, and explorer links.   |
| **Wallet Testing**    | Transfer examples, balance checks, and recorded observations.       |
| **Deployment Notes**  | Deployment transactions, contract roles, and configuration details. |
| **Development Guide** | Repository setup, branches, commits, and contributions.             |


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>FUN TOKEN</h1><p><strong>BlackVault Public Network · Ethereum Sepolia · FUN</strong></p><h3>A test token for exploring how BlackVault’s next features will work.</h3><p>FUN TOKEN (<strong>FUN</strong>) is an ERC-20 token deployed on Ethereum’s <strong>Sepolia test network</strong>. It provides a working token for exploring wallet interactions, testing application features, and understanding how token activity appears on the blockchain.</p><h2>What is FUN used for?</h2><p>FUN provides a practical asset for testing the actions people use when interacting with tokens: viewing a balance, receiving tokens, making transfers, and following transaction results.</p><p>Because these interactions happen on Sepolia, FUN supports a dedicated environment for experimentation and development. It gives BlackVault a way to explore ideas, observe their behavior, and refine the experience through hands-on testing.</p>

<h2>A continuing development role</h2><p>FUN’s usefulness extends beyond its initial deployment. A consistent test asset can support repeated testing, clearer demonstrations, and comparisons between versions of an application.</p><p>As these proposed uses take shape, this wiki will explain the available experiences and how users can participate.</p>

-------------------------------------------------------------------------------------------------------------------------------/

Interface | Technical purpose
-- | --
totalSupply() | Reads the token supply reported by the contract.
balanceOf(account) | Reads the balance assigned to an address.
transfer(to, amount) | Transfers tokens from the calling account.
approve(spender, amount) | Sets a spending allowance for another address.
allowance(owner, spender) | Reads the remaining allowance between two addresses.
transferFrom(from, to, amount) | Supports authorized transfers from another account.
Transfer and Approval events | Provide structured records of token transfers and successful approval calls.

<p>These objectives give FUN a continuing technical role beyond deployment: a consistent asset for testing how application behavior, account execution, and token accounting work together.</p></body></html><!--EndFragment-->


**BlackVault Public Network · ERC-20 · Ethereum Sepolia**

(**FUN**) is BlackVault’s deployed ERC-20 testnet asset. Its purpose is to provide a working contract for examining token accounting, transaction execution, and the interaction between blockchain accounts and application interfaces.

The Sepolia deployment gives this work an observable foundation: contract calls, transaction receipts, event logs, and token balances that can be inspected throughout development.


---------------------------------------------------------------------------------------/


## The Sepolia experience

Interacting with FUN involves executing contract operations on a public Ethereum test network. Transactions are processed by the network, included in blocks, and recorded against Sepolia’s own blockchain state. Sepolia ETH supplies the native asset used for transaction fees. [[Ethereum network documentation](https://ethereum.org/developers/docs/networks/)](https://ethereum.org/developers/docs/networks/)

For a participant, this means working through the complete transaction lifecycle: preparing an action, authorizing its execution, observing confirmation, and checking the resulting contract state. For an application developer, it provides a way to evaluate whether the interface accurately represents what happened on the blockchain.

A balance query can be performed through an RPC call such as `eth_call`. A transfer or approval requires a transaction to persist its changes on the network. These operations exercise different parts of a wallet integration. [[Ethereum JSON-RPC documentation](https://ethereum.org/developers/docs/apis/json-rpc/#eth_call)](https://ethereum.org/developers/docs/apis/json-rpc/#eth_call), [[Ethereum transaction documentation](https://ethereum.org/developers/docs/transactions/)](https://ethereum.org/developers/docs/transactions/)

## Token accounting and contract identity

The ERC-20 model organizes token activity around balances, supply, and spending allowances.

| Interface                        | Technical purpose                                                            |
| -------------------------------- | ---------------------------------------------------------------------------- |
| `totalSupply()`                  | Reads the token supply reported by the contract.                             |
| `balanceOf(account)`             | Reads the balance assigned to an address.                                    |
| `transfer(to, amount)`           | Transfers tokens from the calling account.                                   |
| `approve(spender, amount)`       | Sets a spending allowance for another address.                               |
| `allowance(owner, spender)`      | Reads the remaining allowance between two addresses.                         |
| `transferFrom(from, to, amount)` | Supports authorized transfers from another account.                          |
| `Transfer` and `Approval` events | Provide structured records of token transfers and successful approval calls. |

These interfaces form the standard integration surface for ERC-20 wallets and applications. [[ERC-20 specification](https://eips.ethereum.org/EIPS/eip-20)](https://eips.ethereum.org/EIPS/eip-20)

The supplied FUN deployment record describes three instances with matching runtime bytecode, each recording an initial mint of **20 FUN**. Runtime bytecode describes executable code; each independently deployed instance maintains its own contract storage.

Accordingly, a FUN integration identifies the asset by **network and token contract address**. Its name and symbol provide display information, while balances and allowances are read from the selected instance.

## EIP-7702 and the deployment context

FUN’s recorded deployment path involved an **EIP-7702-enabled delegation mechanism**.

EIP-7702 allows an externally owned account to authorize an existing implementation’s code to execute in that account’s context. This provides a foundation for programmable account behavior while retaining the account’s address.

Two technical layers are relevant:

| Layer                                | Responsibility                                                                  |
| ------------------------------------ | ------------------------------------------------------------------------------- |
| **ERC-20 token contract**            | Defines token accounting, transfers, and spending allowances.                   |
| **Delegated account implementation** | Defines how the account authorizes and executes operations involving contracts. |

This architecture creates opportunities to examine token interactions through programmable accounts. Features such as batching and transaction sponsorship depend on the selected account implementation and supporting infrastructure. [[EIP-7702 specification](https://eips.ethereum.org/EIPS/eip-7702)](https://eips.ethereum.org/EIPS/eip-7702)

## Future development objectives

FUN’s proposed continuing role is to serve as a reusable Sepolia asset for evaluating BlackVault’s token and wallet experiences.

| Development area                   | Intended use of FUN                                                                                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **SafeVault integration research** | Evaluate token discovery, balance display, transfer preparation, and transaction feedback in a dedicated Sepolia development environment. |
| **Allowance workflows**            | Examine how interfaces present spender addresses, approval amounts, allowance changes, and subsequent contract interactions.              |
| **Delegated account testing**      | Investigate ERC-20 execution through compatible programmable accounts and assess supported transaction workflows.                         |
| **Application regression testing** | Repeat defined token operations after software changes and compare interface results with contract state and transaction records.         |



*Explore on Sepolia. Build with BlackVault.*
