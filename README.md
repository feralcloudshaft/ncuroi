> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# vesting-wallet

A linear vesting wallet with a cliff, implemented in roughly 60 lines of Solidity, with no dependencies beyond forge-std for tests.

A vesting wallet answers one question: *how much of this escrow has unlocked by now?* Token teams use it for team and investor allocations, so the schedule is enforced by code rather than by a spreadsheet and good intentions.

## Behaviour

- `vestedAmount(t)` is linear between `start` and `start + duration`, but remains zero until `start + cliff`.
- `releasable()` returns the amount the beneficiary can withdraw right now.
- `release()` pays out everything unlocked so far; the beneficiary can call it repeatedly, and each call sends only the newly unlocked portion.

## Usage

```solidity
VestingWallet wallet = new VestingWallet(
    beneficiary,
    uint64(block.timestamp),   // start
    30 days,                   // cliff
    365 days                   // duration
);
```

Fund it with a plain transfer, then the beneficiary calls `release()`.

## What it deliberately does not do

- **No ERC-20 support.** Only native value moves. A token variant needs its own `IERC20` transfer path and a token address in the constructor.
- **No revocation.** There is no owner escape hatch; add one if you need clawback, but be aware that it completely changes the trust story.
- **No per-release accounting.** `release()` recomputes from the current balance, so anything sent to the contract mid-schedule is released on the same curve. Use a bookkeeping variable if that matters to you.

## Development

```bash
forge install foundry-rs/forge-std
forge test -vvv
```

## License

MIT

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
