# QUBLOK public wallet alpha

[Open wallet](https://qublok-testnet-alpha.skynet-plex.workers.dev/) · [Watch Testnet 3D](https://qublok.org/testnet-3d) · [Report a problem](https://github.com/QUBLOK/testnet-feedback/issues/new/choose)

This public trial uses one ordering service. It is separate from our private validator trials and the World simulation. Test units have no cash value and cannot be exchanged for mainnet funds. The ledger may reset.

## Alpha 05 · Optional passkey protection

Use only disposable test wallets. Link a funded wallet with **Create test passkey** and then **Verify passkey and enable**. Enrolment is permanent in this alpha. Losing your browser data or the passkey can permanently block spending. There is no recovery in this release.

- **Sign and hold** gives you up to 150 seconds to review. Approve or reject with the test passkey. Refresh security after expiry. Rejecting or letting the hold expire leaves your balance unchanged.
- Link a second funded wallet in the same browser only if you want to share a QID. The service can associate these wallets.
- **Emergency freeze** cancels holds and blocks new outgoing payments for every linked wallet. It does not recall a proposal already with the validators. Use the same passkey to unfreeze.
- The wallet service checks passkeys. Two validators still check payment signatures. This is an experimental control and does not guarantee device independence.

For feedback include the browser version, action and any error text. Never post passkeys, credentials, QID, addresses, private keys, QR codes or backup files.

## Alpha 04 · Send two payments together

Open **Send → Add a second payment**. Review both test addresses and amounts before you sign. A pair can go to one or two registered wallets. The combined limit is 100 tQ. Both payments settle together. You will see two history entries with the same block number. Testnet 3D lists them separately.

Both validators now run in the background on separate machines. The second validator key changed at block 13. You can compare [block 12](https://qublok-testnet-alpha.skynet-plex.workers.dev/proof?h=12) and [block 13](https://qublok-testnet-alpha.skynet-plex.workers.dev/proof?h=13). If a validator goes offline the network pauses.

## Settlement since Alpha 03

From block 7, one coordinator proposes each transfer or faucet claim. Both test validators must sign before confirmed balances, activity and the [3D explorer](https://qublok.org/testnet-3d) update. Both validators are under one operator.

**Pending 0/2 or 1/2** means wait. New proposals pause for everyone while a block is pending. Do not resend. A submitted transfer may settle later even if you close your browser. Refresh to see the confirmed balance. If either validator is offline, there is no guaranteed completion time.

**Finalised 2/2** means both signatures were checked. View Details → Block attestations or [block 8](https://qublok-testnet-alpha.skynet-plex.workers.dev/proof?h=8). [Validator heights](https://qublok-testnet-alpha.skynet-plex.workers.dev/checks) show progress, not uptime. For a persistent delay report the block number and approximate time, without keys or personal data.

## Try a signed transfer

1. Create a disposable test wallet and claim 100 tQ.
2. Switch to the second test wallet, create it and claim its 100 tQ. Choose Receive and copy its address.
3. Return to the first wallet. Choose Send, paste the address and enter 10 tQ. Review the full address, then sign.
4. Check recent activity in both wallets. Expect 90 and 110 tQ if nothing else was sent. Testnet 3D checks for new blocks every 30 seconds while visible.

Wait for 2/2 before each subsequent action. One claim per wallet. Maximum 100 tQ per transfer, 1,000 funded wallets and 10,000 blocks including claims. Clearing browser data loses access. No recovery in this release. Addresses, signatures and amounts are public. Do not use personal data or real keys.

[Report a bug or suggest an improvement](https://github.com/QUBLOK/testnet-feedback/issues/new/choose). Include device type, browser version, steps, expected result and actual result. Please write in any language.

**All issues are public.** Keep names, keys, recovery files, device identifiers and unredacted screenshots private. [Send sensitive reports privately](https://github.com/QUBLOK/testnet-feedback/security/advisories/new). No bug bounty is offered. Feedback does not authorise testing other people's accounts or infrastructure.

[Trial results](https://qublok.org/#results) · [Roadmap](https://qublok.org/#roadmap)
