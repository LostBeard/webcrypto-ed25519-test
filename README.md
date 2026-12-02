# webcrypto-ed25519-test

A standalone page (plain WebCrypto, no libraries) that checks two things:

1. **Ed25519 support:** generate a non-extractable key, sign, verify, reject a corrupted signature, refuse to export the private key, export the
   public key as a 44-byte SPKI.
2. **OID checking on import:** an SPKI or PKCS#8 key whose algorithm identifier is **X25519** (1.3.101.110) must be rejected when imported as
   **Ed25519**, and the reverse. The WebCrypto spec's Ed25519 import steps
   ([w3c.github.io/webcrypto, Ed25519 import key](https://w3c.github.io/webcrypto/#ed25519-operations-import-key)) say that if the algorithm
   object identifier is not id-Ed25519 (RFC 8410), the import must throw a `DataError`. The same rule applies to X25519 with id-X25519.

The control tests import the same key bytes with the correct OID, so the only difference between a test that must fail and one that must pass
is the algorithm identifier.

**Run it:** https://lostbeard.github.io/webcrypto-ed25519-test/ (results are on the page; "Copy results" copies a plain-text report).

## Results

| Browser | Ed25519 support | X25519 OID imported as Ed25519 (SPKI / PKCS#8) | Ed25519 OID imported as X25519 (SPKI) |
|---|---|---|---|
| Chrome 159, Windows 11 | all pass | rejected (`DataError`) | rejected (`DataError`) |
| **Firefox 160.0.1**, Windows 11 | all pass | **accepted** as Ed25519 | **accepted** as X25519 |

In Firefox the wrongly imported private key is accepted at import and only fails later, at `sign`, with `OperationError`, so the error appears
far from its cause. Full reports: [`results/`](results/).

Reported to Mozilla: [Bugzilla 2100611](https://bugzilla.mozilla.org/show_bug.cgi?id=2100611).

Found while hardening [SpawnDev.SpawnJS.Cryptography](https://github.com/LostBeard/SpawnDev.SpawnJS.Cryptography) 2.1.6, which now validates the
RFC 8410 encoding itself before calling WebCrypto, so malformed keys fail the same way in every browser and on .NET.

## Files

- `index.html`: the test page (no build step, no dependencies).
- `results/`: plain-text reports from each browser tested.
