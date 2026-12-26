# SupplyChainLedger (Zork Starter Template)

1-click starter template for Supply Chain ledgers in Zork (multi-file imports, keyed entities, resource seals, disputes, String/Bytes metadata, and role-based auth).

Compiles from a single `.zork` source file to:
- **EVM**: native bytecode (`.bin`), strict Yul (`.yul`), and Keccak-256 ABI (`.abi.json`) — Shanghai / Cancun / Osaka
- **Solana**: LLVM IR (`.ll`), Anchor-style IDL (`.idl.json`), and zero-dependency `no_std` Rust SBF crate (`.rs`)
- **Formal Verification**: Z3 SMT invariant proofs via `zorkc verify`

## Quick Start

```bash
cargo install zorkc

# Type-check & verify invariants with Z3
zorkc check supply_chain.zork
zorkc verify supply_chain.zork

# Build for both EVM and Solana
zorkc build supply_chain.zork --target all -o out

# Run live local Anvil EVM tests (requires Foundry anvil/cast + solc)
python3 test_live_anvil.py
```

## Verified Coverage
- **Live EVM (Anvil)**: 152/152 PASS (38 × 4 variants) (Shanghai native `.bin`, Cancun native `.bin`, `solc` Yul Shanghai, `solc` Yul Cancun)
- **Live Solana (Agave 4.4.2)**: 74/74 PASS (37 .ll + 37 .rs) (both `.ll` SBPF v3 and `.rs` SBF)

Built with [Zork](https://github.com/DHOTNetworks/zork).
