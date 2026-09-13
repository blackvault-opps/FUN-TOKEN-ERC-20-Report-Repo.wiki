SafeVault Phase 1 integration documentation
SafeVault Phase 1 – FUN Token integration
Scope:  
Phase 1 focuses on read‑only and basic ERC‑20 operations for FUN within SafeVault on Sepolia.

2.1 Objectives
Expose FUN balances for any Safe or EOA on Sepolia.

Enable ERC‑20 transfers via Safe transaction builder.

Standardize metadata loading from canonical tokenlists.

Validate infrastructure for future multi‑asset support.

2.2 Components
Token metadata source: tokenlists/fun.tokenlist.json

On‑chain contract: contracts/FunToken.sol

SafeVault adapter: safevault/funToken.ts

Transaction builder: safevault/safeTransactions.ts

Wiki documentation: wiki-export/SafeVault-Integration/FUN-Integration.md

2.3 Data flow
Metadata load:

Read FUN entry from fun.tokenlist.json.

Expose symbol, decimals, address, logoURI.

Balance read:

Use getFunBalance(provider, safeAddress)

Display in SafeVault UI.

Transfer build:

User inputs to, amount.

buildFunTransferTx(to, amount) returns Safe‑compatible tx object.

SafeVault passes tx to Safe API.

Execution & confirmation:

Safe signs and executes transaction.

SafeVault polls for receipt and updates balance.

interface FunBalance {
  address: string;
  balance: bigint;
  decimals: number;
  symbol: string;
}

interface SafeTransaction {
  to: string;
  data: string;
  value: string;
}

5 Phase 1 completion criteria
FUN visible in SafeVault asset list.

Balance accurate for multiple Safes.

Transfer flow tested end‑to‑end.

Documentation frozen and tagged v1.0.0-FUN.

