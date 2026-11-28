# Results

## Attack Matrix

Server offers version 2, device has version 1.

| Attack | Rejected by |
| --- | --- |
| None (baseline) | Accepted |
| Payload tampering | Check 5: Payload hash |
| Version spoofing | Check 3: Signature |
| Forgery with recomputed hash | Check 3: Signature |
| Signature stripping | Check 3: Signature |
| Signature corruption | Check 3: Signature |
| Re-signing with attacker key | Check 3: Signature |
| Unknown signing key | Check 2: Key ID |
| Replay of an old release | Check 4: Anti-rollback |
| Truncated package | Check 1: Format |
| Wrong magic bytes | Check 1: Format |
| Lying length field | Check 1: Format |
| Mix and match payload | Check 5: Payload hash |

## Version Cases

| Case | Server sends | Device has | Outcome |
| --- | --- | --- | --- |
| Newer version | v2 | v1 | Accepted |
| Same version | v1 | v1 | Rejected at check 4 |
| Older version | v1 | v2 | Rejected at check 4 |
| Fresh device | v2 | None | Accepted |
| Replayed old release | v1 | v1 | Rejected at check 4 |
| Replay on fresh device | v1 | None | Accepted (known limitation) |

## Secure Message Module

| Intruder | Encryption on | Encryption off |
| --- | --- | --- |
| None | Delivered | Delivered |
| Eavesdropping | Delivered, content hidden | Delivered, content readable |
| Tampering | Stopped by GCM tag | Stopped by signature |
| Impersonation | Stopped by signature | Stopped by signature |
| Signature stripping | Stopped by signature | Stopped by signature |

## Performance

| Operation | Readings | Mean (ms) |
| --- | --- | --- |
| SHA-256 of 1 KiB payload | 2000 | 0.0012 |
| RSA-2048 sign | 200 | 2.858 |
| RSA-2048 verify | 1000 | 0.423 |
| AES-GCM encrypt (14 bytes) | 2000 | 0.0396 |
| AES-GCM decrypt and tag check | 2000 | 0.0486 |
| RSA-OAEP wrap key | 500 | 0.458 |
| RSA-OAEP unwrap key | 200 | 2.754 |

Measured on an Intel Core i5-11400H with 15.7 GB of memory running Windows 11.
