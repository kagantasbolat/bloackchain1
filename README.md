 # Blockchain Assignment 1
/Users/kagantasbolat/.local/bin/python3.15 -m unittest discover -s tests -v
Group: SE - 2502 
Student name: Tasbolat Kagan 
File uploaded in Zip format! 

> **Warning (Learning project only):** This code is simplified and has not been audited. Never use it for real data or real money.  
> **Files containing machine-generated lines:** `sha256.py`, `merkle.py`, `ledger_store.py`, `node_ops.py`, `main.py`, `tests/test_chain.py`.

A small, local Bitcoin-style blockchain implemented in Python with no cryptographic or blockchain libraries. Two console clients share a single JSON file, add text records, mine blocks using simple Proof of Work (`00`), verify the chain, and check Merkle inclusion proofs.

---

## Project Structure

| File | Description |
| :--- | :--- |
| `sha256.py` | Hand-style SHA-256 implementation from scratch (separate module imported by other parts) + `diff_bits()` for the avalanche effect. |
| `merkle.py` | Merkle tree construction, `merkle_root_synthetic()`, proof generation (`build_proof`), and proof verification (`verify_proof`). |
| `ledger_store.py` | Atomic JSON storage using a temporary file and `fcntl.flock` lock so multiple clients safely share one file. |
| `node_ops.py` | Canonical block header hashing, genesis creation, Proof of Work mining (`gen_mine_next_block`), and full chain verification (`check_chain_neural`). |
| `main.py` | Interactive console client (`auto_main`) with two-terminal support and an avalanche bit-check option. |
| `tests/test_chain.py` | Unit tests for SHA-256 vectors, avalanche effect, Merkle roots/proofs, mining, verification, and tamper detection. |
| `PROMPTS.md` | Log of prompts used with AI assistants. |
| `report/draft.md` | Draft report before final PDF formatting. |

### AI / Marking Conventions
Per assignment rules:
- `merkle_root_synthetic` in `merkle.py` uses `# synthetic`.
- `gen_mine_next_block` in `node_ops.py` uses `# generated`.
- `check_chain_neural` in `node_ops.py` uses `# neural` and `(neural)` in output messages.
- Menu functions in `main.py` start with `auto_` and use `# auto`.

---

## How to Run (VS Code / Terminal)

Requires **Python 3.10+** (standard library only, no `pip install` needed).

### 1. Run unit tests
```bash
python3 -m unittest discover -s tests -v
```

### Run of test

```
/Users/kagantasbolat/.local/bin/python3.15 -m unittest discover -s tests -v
```


### 2. Start two clients sharing the same file
Open two terminal windows in the project folder:

**Terminal 1 (`Miner1`):**
```bash
python3 main.py Miner1 --file demo_chain.json
```

**Terminal 2 (`Miner2`):**
```bash
python3 main.py Miner2 --file demo_chain.json
```

Both clients re-read `demo_chain.json` before every command, so blocks mined in one window are immediately visible in the other.

---

## Demonstration Scenario

1. In **Miner1**, choose `1. Add a record` and add:
   - `Alice -> Bob: 30`
   - `Bob -> Carol: 10`
   - `Carol -> Alice: 5`
2. In **Miner1**, choose `3. Mine` to create Block 1.
3. In **Miner2**, choose `4. Verify` — it sees Block 1 and confirms the chain is valid.
4. In **Miner2**, add a record and choose `3. Mine` to create Block 2.
5. In either client, choose `6. Check a record with a Merkle proof` to verify a single record.
6. Edit a record inside `demo_chain.json` manually (e.g., change `30` to `999`) and run `4. Verify` — the client reports `Block 1: wrong Merkle root (neural)`.

---

## Hash Algorithm & Known Limits

- **Algorithm:** SHA-256 (standard 64 rounds, big-endian padding, lowercase hex output).
- **Proof of Work:** Two leading hexadecimal zeros (`00`), ~256 expected attempts per block.
- **Known limits:**
  - No accounts, private/public keys, digital signatures, or balance checks.
  - Local file storage only (no P2P networking).
  - Re-mining an old block and all subsequent blocks would produce a valid alternative chain locally.
  - `fcntl` file locking is Unix/macOS-only (on Windows it falls back to unlocked writes).
