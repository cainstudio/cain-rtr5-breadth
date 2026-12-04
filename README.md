# RTR-5 — generator breadth is non-monotone

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `rtr5-breadth-2026-12-04`.

- OMEGA seal: **OMEGA-000001967** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_rtr5_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
