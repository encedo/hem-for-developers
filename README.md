# Encedo HEM for developers

The starting point for building on the **Encedo HEM** (Hardware Encryption
Module): where the API is described, which SDK to pick, how to test without a
device, and open-source projects to learn from.

The HEM is a hardware security module with a REST API over HTTPS. Keys are
generated and used inside the device and never leave it: your code sends a
request ("sign this", "derive a shared secret with this public key") and gets
back the result. Two form factors answer the same API:

- **Encedo PPA** (Personal Privacy Assistant): a USB device for one person.
- **Encedo EPA** (Enterprise Privacy Appliance): a 19" rack appliance with
  several HEM nodes.

Everything here targets **firmware 1.3 and later**.

## Start here

1. **Get a module to talk to.** A device, or a free virtual one on the
   [HEM Playground](https://playground.ence.do): register a prefix and get
   `https://<prefix>.playground.ence.do`, which answers the HEM REST API 1.3
   with real cryptography. No hardware needed.
2. **Read how the API works.** [General information](https://encedo.github.io/hem-api-docs/preliminary/general-information),
   [Protocol](https://encedo.github.io/hem-api-docs/preliminary/protocol), then [Authorization](https://encedo.github.io/hem-api-docs/reference/api-reference/authorization):
   every call needs a short-lived token with the right scope. Try calls in the
   [API tester](https://encedo.github.io/hem-api-docs/api-tester).
3. **Pick an SDK** (below). It does the token handling, the password key
   derivation and the encoding for you.
4. **Find a project close to yours** in [Example projects](#example-projects)
   and read how it uses the SDK.

## Documentation

| What | Where |
|---|---|
| HEM API Developer Manual | [encedo.github.io/hem-api-docs](https://encedo.github.io/hem-api-docs/) ([source](https://github.com/encedo/hem-api-docs)) |
| What changed in firmware 1.3 | [What's new](https://encedo.github.io/hem-api-docs/preliminary/whats-new) |
| Interactive API tester | [API tester](https://encedo.github.io/hem-api-docs/api-tester) |
| OpenAPI 3.0 description (source of truth for API facts) | [openapi_1.3.1.yaml](https://encedo.github.io/hem-api-docs/openapi_1.3.1.yaml) |
| How each crypto operation works inside (figures) | [Crypto flows](https://encedo.github.io/hem-api-docs/reference/crypto-flows) |
| JavaScript SDK: every operation with code | [hem-sdk-js/EXAMPLES.md](https://github.com/encedo/hem-sdk-js/blob/main/EXAMPLES.md) |
| Moving code from firmware 1.2 to 1.3 | [hem-sdk-js/MIGRATION.md](https://github.com/encedo/hem-sdk-js/blob/main/MIGRATION.md) |
| Device attestation: CAs, CRLs, online checker | [pki.encedo.com](https://pki.encedo.com/), [attest.encedo.com](https://attest.encedo.com/), [encedo/attest-pki-website](https://github.com/encedo/attest-pki-website) |
| Reporting a security issue | [Report an issue](https://encedo.github.io/hem-api-docs/security/report-an-issue) |

API areas: [System](https://encedo.github.io/hem-api-docs/reference/api-reference/system) (incl. attestation) ·
[Authorization](https://encedo.github.io/hem-api-docs/reference/api-reference/authorization) ·
[Key management](https://encedo.github.io/hem-api-docs/reference/api-reference/key-management) ·
[Cryptography](https://encedo.github.io/hem-api-docs/reference/api-reference/cryptography-operations)
(HMAC, EdDSA/ECDSA, ECDH, AES, wrap/unwrap, HPKE, KDF, OTP, random, ML-DSA, ML-KEM, X-Wing) ·
[Audit log](https://encedo.github.io/hem-api-docs/reference/api-reference/audit-log) ·
[Storage](https://encedo.github.io/hem-api-docs/reference/api-reference/storage)

## SDKs

| Language | Repository | Status | Runs on |
|---|---|---|---|
| JavaScript / TypeScript | [encedo/hem-sdk-js](https://github.com/encedo/hem-sdk-js) | Reference SDK, firmware 1.3 | Browser (Chrome 113+, Firefox 130+) and Node.js 22+; no dependencies; TypeScript types included |
| Go | [encedo/hem-sdk-go](https://github.com/encedo/hem-sdk-go) | Firmware 1.3, used in production projects | Go 1.23+; only `golang.org/x/crypto` |
| Rust | [encedo/hem-sdk-rust](https://github.com/encedo/hem-sdk-rust) | Early (0.1) | Rust 1.80+, async (tokio), rustls |
| PHP | [encedo/hem-sdk-php](https://github.com/encedo/hem-sdk-php) | Planned | – |

**Which one?** The JavaScript SDK is the reference: the others follow its
flows, error codes and wire format, so its [EXAMPLES.md](https://github.com/encedo/hem-sdk-js/blob/main/EXAMPLES.md)
is useful whatever language you write in. For a web app or a Node.js service
use it directly. For a CLI tool, a daemon or a desktop app pick Go (the most
mature after JS) or Rust.

### JavaScript

```bash
npm install github:encedo/hem-sdk-js
```

```js
import { HEM } from '@encedo/hem-sdk';

const hem = new HEM('https://<prefix>.playground.ence.do');
await hem.hemCheckin();                                     // once, first
await hem.authorizePassword('my-password', 'keymgmt:list');
const { list, total } = await hem.listKeys();
```

### Go

```bash
go get github.com/encedo/hem-sdk-go
```

```go
import hem "github.com/encedo/hem-sdk-go"

c := hem.NewClient("https://<prefix>.playground.ence.do", hem.Config{})
if err := c.Checkin(ctx); err != nil { /* ... */ }           // once, first
tok, err := c.AuthPassword(ctx, []byte("my-password"), "keymgmt:list", 300)
page, err := c.ListKeys(ctx, tok, hem.ListOpts{})
```

The API is documented in the doc comments of
[client.go](https://github.com/encedo/hem-sdk-go/blob/main/client.go).

### Rust

```toml
[dependencies]
hem-sdk = { git = "https://github.com/encedo/hem-sdk-rust" }
```

```rust
use hem_sdk::{AuthOptions, Hem, HemOptions};

let hem = Hem::new("https://<prefix>.playground.ence.do", HemOptions::default())?;
println!("{}", hem.get_version(None).await?);
let token = hem
    .authorize_password(Some("my-password"), "keymgmt:list", AuthOptions::default())
    .await?;
```

## Testing without hardware

- **[HEM Playground](https://playground.ence.do)** ([source](https://github.com/encedo/hem-playground)):
  virtual modules that answer the HEM REST API 1.3 the way a PPA does, with the
  same endpoints, checks and status codes. The
  [Manager](https://manager.playground.ence.do) opens them in the browser.
  **Nothing in a virtual module is secret**: its keys are kept on a shared
  server. Use test keys and test data only.
- **[hem-api-tester](https://github.com/encedo/hem-api-tester)**: PHP scripts,
  one per API area, that exercise a module end to end (part of the Common
  Criteria test procedure). It includes a simulator of the mobile
  authenticator, so pairing and phone approval can be tested without a phone.
  Good for checking that your module, real or virtual, behaves as documented.

## Example projects

All open source. Each one shows a real use of the HEM, from a single signature
to a full application.

### Identity and sign-in

| Project | What's in it | SDK |
|---|---|---|
| [encedo-oidc](https://github.com/encedo/encedo-oidc) | OpenID Connect identity provider whose signing keys (Ed25519 or P-256/384/521) live in the HEM; every token signature is approved on the phone or with a passphrase. Node.js 22, Express, Redis. | hem-sdk-js (submodule) |
| [encedo-authenticator](https://github.com/encedo/encedo-authenticator) | The mobile authenticator (Android, iOS): the phone half of every sensitive operation, the module asks and the phone signs. Tauri 2, Rust, Svelte 5. Its [docs/PROTOCOL.md](https://github.com/encedo/encedo-authenticator/tree/main/docs) describes the protocol. | none (implements the authenticator side) |
| [hem-ssh-agent](https://github.com/encedo/hem-ssh-agent) | SSH agent with non-exportable Ed25519 keys in the HEM, for `ssh`, `git` and commit signing; works with OpenSSH, Git and PuTTY. Approval by password or on the phone. Experiment. | hem-sdk-rust (agent), hem-sdk-go (tray window) |

### Secure messaging and mail

| Project | What's in it | SDK |
|---|---|---|
| [encedo-chat](https://github.com/encedo/encedo-chat) | Peer-to-peer messenger: end-to-end encrypted, post-quantum hybrid, long-term identity keys in the HEM, no server-side history. TypeScript. | hem-sdk-js (submodule) |
| [encedo-meet](https://github.com/encedo/encedo-meet) | Video conferencing based on Jitsi, end-to-end encrypted by default, keys from the HEM. React, TypeScript. | hem-sdk-js (bundled) |
| [encedo-pgp-js](https://github.com/encedo/encedo-pgp-js) | OpenPGP library: encrypt, decrypt, sign and manage keys with Ed25519 signing and X25519 ECDH done on the device. Node.js and browser, on openpgp.js. | hem-sdk-js |
| [carbonio-pgp-ui](https://github.com/encedo/carbonio-pgp-ui) | Plugin for the Carbonio mail server: OpenPGP in the web mail with keys in the HEM. | hem-sdk-js + encedo-pgp-js |
| [encedo-wkd](https://github.com/encedo/encedo-wkd) | Web Key Directory server, so OpenPGP clients find your users' public keys. Python, standard library only. | none (companion to the above) |
| [carbonio-oidc-connector](https://github.com/encedo/carbonio-oidc-connector) | Adds OIDC single sign-on to Carbonio, for example with encedo-oidc as the provider. Python. | none (companion to encedo-oidc) |

### Encryption of files and networks

| Project | What's in it | SDK |
|---|---|---|
| [encedo-wg-hsm](https://github.com/encedo/encedo-wg-hsm) | WireGuard whose private key is generated in the HEM and never leaves it; every handshake calls the module. Works against a stock WireGuard server. Go, v0.9. | hem-sdk-go |
| [vault](https://github.com/encedo/vault) | Encrypted volumes (gocryptfs on Linux, cppcryptfs on Windows) whose master key is protected by X25519 keys in the HEM; sharing with several users and revoking them. | hem-sdk-go |
| [cloud-vault](https://github.com/encedo/cloud-vault) | Encrypted folders in Google Drive, OneDrive or Nextcloud, with the key on the HEM. Early, not yet run against hardware. | hem-sdk-go |

### Device management and key ceremonies

| Project | What's in it | SDK |
|---|---|---|
| [encedo-manager](https://github.com/encedo/encedo-manager) | The web Manager built into the PPA: personalisation, sign-in (password, phone, 24 words), keychain, secure drive, audit log, upgrades. Plain ES modules, no framework. The most complete example of the JS SDK. | hem-sdk-js (submodule) |
| [key-orchestrator](https://github.com/encedo/key-orchestrator) | One key held in several HEM modules: a ceremony run between modules over a simple HTTP board. Concept, v0; README in Polish. | hem-sdk-js (bundled) |
| [encedo-pkcs11](https://github.com/encedo/encedo-pkcs11) | PKCS#11 module so OpenSSL, Firefox (NSS), OpenSSH and others can use the HEM. Skeleton: the full PKCS#11 interface is in place, the device backend is not. | – |

### Attestation and firmware

| Project | What's in it |
|---|---|
| [attest-pki-website](https://github.com/encedo/attest-pki-website) | The CAs that attest HEM devices, the online token checker and `attest_verify`, a CLI that verifies a HEM attestation token including proof of possession. Read this to check that a key really lives in a genuine HEM. |
| [hem-libjwt](https://github.com/encedo/hem-libjwt) | The JWT library files built into the HEM firmware (MPL-2.0). |
| [firmware-signer](https://github.com/encedo/firmware-signer) | Signs firmware images. |
| [hex2dfu](https://github.com/encedo/hex2dfu) | Converts Intel HEX to STM32 DFU. |

## For AI agents

This page is meant to be read by coding agents too. When you write code for
the HEM:

- Take endpoint names, fields, scopes and status codes from the
  [OpenAPI description](https://encedo.github.io/hem-api-docs/openapi_1.3.1.yaml), not from memory; the
  [manual](https://encedo.github.io/hem-api-docs/) explains them.
- Use an SDK rather than raw HTTP: authorization involves a PBKDF2 key
  derivation, an X25519 exchange and signed tokens that are easy to get
  subtly wrong. [hem-sdk-js/EXAMPLES.md](https://github.com/encedo/hem-sdk-js/blob/main/EXAMPLES.md)
  has a working call for every operation.
- Run against a [Playground](https://playground.ence.do) module, never a
  device holding real keys, unless the person you work for says otherwise.
- Ask for the smallest token scope that does the job (`keymgmt:list`, a
  per-key `keymgmt:use:<kid>`, …): the device enforces it.

## License

The SDKs and most projects listed are MIT licensed; check each repository.
