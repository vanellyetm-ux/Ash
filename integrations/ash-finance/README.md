# ASH Finance — chain discovery and state-multiplier integration

## Current implementation boundary

This integration is a read-only discovery and accounting design. It does not connect a wallet, sign transactions, broadcast transactions, custody assets, or execute payments.

The ASH token address supplied by the project owner is:
`0x0Ec0c7d565273A79494Cc3c1A4BEbeDcBe11d443`

The address is a 20-byte EVM-style address, but an address alone does not encode a chain ID. Do not derive or guess the network from the address.

## Chain discovery fallback

Use this order for a chain identity check:

1. Search the exact checksummed address on supported chain explorers and record each result with retrieval time and URL.
2. Treat an explorer page that labels the address as an EOA, with no contract creation or bytecode evidence, as a negative result for that network — not as proof that the address is invalid on all networks.
3. For a network supplied by the owner or evidenced by official project documentation, select an official or otherwise trusted RPC endpoint from a versioned provider registry.
4. Call JSON-RPC `eth_chainId` and compare the returned hexadecimal chain ID with the expected network registry entry.
5. Call `eth_getCode(address, "latest")`. Empty bytecode (`0x`) means no deployed contract at that address on that network at that block.
6. If bytecode exists, perform read-only `eth_call` for ERC-20 metadata selectors `name()`, `symbol()`, and `decimals()` where supported. Record failures explicitly; do not infer metadata.
7. Verify source/ABI, deployment transaction, official project association, and token mapping independently before setting identity to VERIFIED.

## Probe results

See `chain-probe-results.json`. The current explorer checks returned EOA/no-transaction pages on Ethereum, Base, and Polygon. Arbitrum, BNB Smart Chain, Optimism, and Avalanche explorer fetches were blocked by the browser provider, so those networks are UNCHECKED — not negative.

## State multiplier boundary

The phrase “ASH finance state multiplier” has no confirmed formula or semantic definition in the repository's current source. Do not invent a factor or apply a multiplier to balances, market prices, redemption value, or settlement amounts.

Before implementation, the owner must define:
- what state is being multiplied (valuation confidence, lifecycle state, asset quantity, allocation, or another measure);
- the factor's source and allowed range;
- whether it changes display-only scenario values or any accounting quantity;
- the transition rules and audit fields.

Until then, use `state_multiplier_status = "SPEC_REQUIRED"` and keep the multiplier unset. A neutral factor of 1.0 may be used only as an explicit mathematical identity in a test fixture, never as a default economic assumption.

## Connection status

- GitHub source repository: readable through the connected GitHub account.
- Blockchain RPC provider: NOT_CONFIGURED.
- Chain identity: UNRESOLVED.
- Wallet/custody: NOT_CONFIGURED.
- Transaction execution: DISABLED.
- Ledger writes: local/repository design only; no external financial service writes.

Keep secrets in an approved secret manager or environment references. Never commit API keys, seed phrases, private keys, or wallet passwords.
