# Nostr NIP-51 List Validator

Validate NIP-51 list and set events against the spec.

Validates a Nostr NIP-51 list/set event offline: kind must be a standard list kind (10000-10102 range set) or a set kind (30000-39092 set), set kinds require exactly one non-empty d tag, duplicate item tags are rejected, p/e item values must be 64-hex, and a item values must match kind:pubkey:d. Reports valid, is_set, item_counts, and named errors.

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 nip51_list.py event.json  # kind 30000 set with one d tag and one p item
{
  "valid": true,
  "kind": 30000,
  "is_set": true,
  "item_counts": {
    "p": 1
  },
  "errors": []
}
```

## Limits

Structural validation only; it does not verify the event signature, decrypt private (encrypted) list content, or contact relays.

## Get it

- **Payhip:** https://payhip.com/b/kEBeM ($7)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
