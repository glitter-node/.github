
# Glitter G7 Package Signing Key

Glitter extensions for Gnuboard7 may be distributed with detached Ed25519 package signatures.

## Publisher Information

| Field | Value |
| --- | --- |
| Publisher | Glitter Gim |
| Brand | Glitter.kr |
| Signer label | `glitter-gim` |
| Vendor scope | `glitter` |
| Algorithm | Ed25519 |
| Artifact digest | SHA-256 |
| Key ID | `glitter-gim:1ec26b370a5944da` |
| Public key (Base64) | `3XbD69Lb6YJDt4EP8c2CstiqnFMj27Su4p5HtS8vsbk=` |

## Official Verification

Publisher page: https://glitter.kr/g7-signing-key

Machine-readable public key:
https://glitter.kr/.well-known/g7-signing-key.json

## Register in Gnuboard7

1. Navigate to Settings → Security → Extension Trust Keys.
2. Verify the public key, signer label, vendor scope, and current key status.
3. Register the public key only if you choose to trust the publisher.
4. For manual installation, upload both the ZIP package and its detached `.sig.json` signature file.

A valid signature confirms that the package matches the signed artifact and the registered public key. It does not guarantee software safety.

Gnuboard7 does not automatically register the trust key from the publisher URL.

## Key Lifecycle

Verify the current key status using the official Glitter.kr JSON endpoint before registering the key.

Never publish private keys or signing seeds.
