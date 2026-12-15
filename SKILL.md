# Wallet Fleet Relay — travelling-pot mints and NFT consolidation

One pot of gas money travels through a fleet of wallets. Never fund each
wallet separately: the pot moves into a wallet, does its one job there, and
the remainder travels on to the next wallet. Proven on Ethereum mainnet
(This Noun Does Not Exist, 13–14 Dec 2026): 27 free mints chained from a
single pot, then NFT consolidation toward the main wallet by the same relay.

## Preconditions

- Know the fleet: wallet list, addresses, and where each recovery file lives
  (`~/workspace/user-wallets/`, mode 0600). Load keys from the recovery
  files at runtime; never print a mnemonic or key in chat, logs, or commits.
- Name the chain before any number is discussed. This playbook was proven on
  Ethereum mainnet; gas figures below are mainnet figures.
- Inventory first: read every wallet's balance and NFT holdings before
  moving anything. Sum the whole fleet's gas money before promising an
  outcome — if the total pot is below the total transfer cost, say so
  plainly and state what the pot CAN finish.

## Mode A — Relay consolidation (move NFTs to the main wallet)

1. Order the wallets so the pot starts where the largest remainder sits.
2. Move the pot into the next wallet that holds an NFT (plain ETH transfer,
   one transaction, wait for the receipt).
3. From that wallet, transfer its NFT to the main wallet
   (`transferFrom`, gas limit 56,000 was sufficient on mainnet).
4. Verify before moving on: receipt status 0x1 AND `ownerOf(tokenId)` now
   returns the main wallet. A hash is not a completed transfer.
5. Sweep whatever ETH remains to the next NFT-holding wallet and repeat.
6. Log every step in a chain log: timestamp, from, to, tokenId, tx hash,
   verified owner after the transfer.

## Mode B — Chained free mints (one claim per wallet)

1. Start the pot in the first wallet. Mint the free claim (gas only) and
   wait for the receipt; verify the NFT balance is 1.
2. Sweep the wallet's ENTIRE remaining balance to the next wallet, then
   mint there. Repeat down the fleet.
3. Stop when the remaining pot is below one mint's gas estimate. Report the
   exact stopping wallet and the leftover amount; never top up or ask for a
   top-up unless the operator orders it.

## Gas discipline

- Price gas from the latest block's baseFeePerGas plus a margin; never
  trust raw `eth_gasPrice`.
- Send one transaction at a time per wallet and wait for its receipt —
  nonce order is the relay's order.
- Dust rule: when a wallet's remainder cannot cover a transfer at the
  current base fee (a mainnet ERC-721 transfer costs roughly 0.0000061 ETH
  at ~0.12 gwei base fee), do NOT abandon the transfer. Submit it with
  maxFeePerGas capped at the maximum the balance can afford and let it sit
  pending until the base fee dips below the cap. Record the pending hash,
  nonce, gas limit, and cap so a later session can check whether it mined
  instead of resubmitting.
- Never resubmit a transfer whose outcome is unknown; check the pending
  transaction and the current owner first.

## Reporting

- Report counts that are verified on-chain: minted, transferred, resting
  place of the pot, and what remains blocked by dust — with the arithmetic
  shown (total pot vs per-transfer cost).
- Never invent a hash, balance, or live status. If a figure was not
  recovered from the chain, say it was not recovered.
