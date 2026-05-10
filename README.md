# X25519-MLKEM768-demo

An interactive walkthrough of the hybrid TLS 1.3 key exchange the
internet is converging on — one self-contained HTML file that runs
classical X25519 and post-quantum ML-KEM-768 side by side and combines
them through HKDF-SHA-256.

Open `index.html` in any modern browser and step through the six-message
hybrid handshake, watch each side compute its half, see what's on the
wire, and play with HKDF combining secrets into a single session key.

- **Live (GitHub Pages):** <https://harpoonsecurity.github.io/X25519-MLKEM768-demo/>
- **Live (mirror):** <https://theqissilent.app/apps/x25519-mlkem768.html>

## What it shows

### Why hybrid?
- The "harvest now, decrypt later" threat that motivates post-quantum
  KEX even before quantum computers exist.
- The counter-risk: lattice cryptography is too new to deploy standalone
  — only a handful of years of public attack research, and recent
  side-channel issues like the KyberSlash family.
- Why running both classical and PQ in parallel is the practical answer:
  break-everything-or-break-nothing.

### The two halves
- **X25519** — ECDH on Curve25519 (Bernstein, 2006). Spec sheet with
  byte sizes and security levels.
- **ML-KEM-768** — module-LWE KEM, FIPS 203. Spec sheet showing the
  asymmetry between public-key sizes (1184 B) and secret keys (2400 B).

### The handshake, step by step (interactive)
- Six-step walkthrough using toy parameters: a 17-point elliptic curve
  for ECDH and a 4-dimensional LWE KEM mod 17.
- Three-column layout: Client | Wire | Server. Each step highlights
  who's computing, what gets sent, and what gets stored.
- Step controls (Prev / Next / Finish / Reset / Randomize) with rich
  educational notes for each phase.
- Auto-retries the toy KEM if a rare noise overflow would cause a
  decapsulation mismatch — so the demo always converges.

### HKDF — the combiner (real Web Crypto)
- Interactive HKDF-SHA-256 playground using your browser's actual
  `SubtleCrypto.deriveBits` implementation.
- "Load from handshake" button auto-fills the toy hybrid IKM.
- Configurable IKM, salt, info, and output length. Watch how each
  parameter affects the derived key.

### Wire format and deployment
- Byte-by-byte breakdown of `ClientHello.key_share` and
  `ServerHello.key_share` for the X25519MLKEM768 named group
  (codepoint `0x11ec`).
- Deployment timeline from 2022 (Cloudflare's first experimental
  draft codepoint) through 2026 (>40% of public-web TLS handshakes)
  to 2033 (CNSA 2.0 deadline for U.S. national security systems).
- A note on hybrid vs. pure-PQ trade-offs: general-purpose TLS uses
  hybrid; CNSA 2.0 specifies ML-KEM-1024 only.

## Implementation notes

Everything is in one file (`index.html`) — HTML, CSS, and a from-scratch
JavaScript implementation that includes:

- BigInt-based elliptic curve arithmetic over F<sub>17</sub> (point
  addition, doubling, scalar multiplication).
- Toy LWE Regev encryption (encaps/decaps) in dimension 4 over F<sub>17</sub>.
- A six-step state machine for the protocol walkthrough with prev/next
  scrubbing.
- Real HKDF-SHA-256 via Web Crypto's `SubtleCrypto.deriveBits` — the
  same implementation that runs your actual TLS handshakes.

Verified against:

- 2,000-trial ECDH symmetry: `a·B = b·A` matched on 2000/2000 trials.
- 2,000-trial KEM round-trip: 1999/2000 (one rare noise-overflow
  failure, handled by auto-retry in the demo).
- Worked example: `a = 6`, `b = 13`, `A_X = (16, 13)`, `B_X = (16, 4)`,
  shared point `(6, 3)`.

The toy parameters carry no security; real X25519 uses 256-bit scalars
and real ML-KEM-768 uses 256-coefficient polynomials. The structure is
faithful — the bytes are not.

## Part of

This is one app in a small, growing collection of cryptography
demonstrations at <https://theqissilent.app/>.

## License

The MIT License (MIT)

Copyright (c) 2026 Jim Walker (<https://www.linkedin.com/in/jimwalker80/>)
