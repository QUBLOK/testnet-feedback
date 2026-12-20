# QUBLOK public wallet alpha

[Open wallet](https://qublok-testnet-alpha.skynet-plex.workers.dev/) · [Watch Testnet 3D](https://qublok.org/testnet-3d) · [Report a problem](https://github.com/QUBLOK/testnet-feedback/issues/new/choose)

This public trial uses one ordering service. It is separate from our private validator trials and the World simulation. Test units have no cash value and cannot be exchanged for mainnet funds. The ledger may reset.

## Block verification in Alpha 02

Each block is recorded by one service. Two test verifiers check the payment signature, balances, supply and order after recording. The wallet displays the highest block checked by both. A verifier may be offline or catching up. Payments can still be recorded and spent before verification. This is a centralised alpha with additional checks.

Use **Details → Block attestations** to see the signatures for a block. The public [verification dashboard](https://qublok-testnet-alpha.skynet-plex.workers.dev/checks) shows heights, not device availability. If verification stalls, share the block number in an issue without any personal data.

## Try a signed transfer

1. Create a disposable test wallet and claim 100 tQ.
2. Switch to the second test wallet, create it and claim its 100 tQ. Choose Receive and copy its address.
3. Return to the first wallet. Choose Send, paste the address and enter 10 tQ. Review the full address, then sign.
4. Check recent activity in both wallets. Expect 90 and 110 tQ if nothing else was sent. Testnet 3D checks for new blocks every 30 seconds while visible.

Wait a few seconds between actions. One claim per wallet. Maximum 100 tQ per transfer, 1,000 funded wallets and 10,000 blocks including claims. Clearing browser data loses access. No recovery, second approval or emergency freeze in this release. Addresses, signatures and amounts are public. Do not use personal data or real keys.

[Report a bug or suggest an improvement](https://github.com/QUBLOK/testnet-feedback/issues/new/choose). Include device type, browser version, steps, expected result and actual result. Please write in any language.

**All issues are public.** Keep names, keys, recovery files, device identifiers and unredacted screenshots private. [Send sensitive reports privately](https://github.com/QUBLOK/testnet-feedback/security/advisories/new). No bug bounty is offered. Feedback does not authorise testing other people's accounts or infrastructure.

[Trial results](https://qublok.org/#results) · [Roadmap](https://qublok.org/#roadmap)
