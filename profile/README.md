# Pulsar Dynamic Technologies

### *Defined by Dynamics*

**Open-source software built to adapt to your workflow, with complete user control.**

## About Us

**Pulsar Dynamic Technologies** is an open-source software organization dedicated to crafting versatile, high-performance tools that fit a wide range of needs. We believe great software shouldn't lock you in or limit how you work; everything we build is designed around flexibility, modularity, and putting full control back into the hands of the user.

## Our Ecosystem

As of current time, we organize our work across two primary domains: **AI & Speech** and **Audio & Media**.

| Project | Visibility | Description |
| ----- | ----- | ----- |
| **Adria** | Private | A custom Language Model paired with a flexible, modular library for seamless integration and experimentation. |
| **[Kikite](https://github.com/Pulsar-DT/kikite)** | Public | A sleek, cross-platform OpenSubsonic music player built for effortless listening across all your devices. |
| **[Kotoba](https://github.com/Pulsar-DT/kotoba)** | Public | A locally-runnable, multi-language speech tutoring AI designed for private, accessible language learning. |
| **[Onzoku](https://github.com/Pulsar-DT/onzoku)** | Public | A lightweight, Go-based OpenSubsonic companion server and the official backend powering Kikite. |
| **Vocaformer** | Private | An open-source, transformer-based vocal synthesis engine pushing the boundaries of expressive audio generation. |

## Release Verification & Signing Key

Official GitHub Releases across Pulsar Dynamic Technologies repositories are signed with our organization-wide OpenPGP release signing key and backed by GitHub Artifact Attestations (Sigstore).

- **Primary Key Fingerprint:** `F730 F798 A424 A299 48F2 8E1B F886 DD85 0B86 6AE8`
- **Compact Fingerprint (for `validpgpkeys`):** `F730F798A424A29948F28E1BF886DD850B866AE8`
- **Public Key File:** [`SIGNING_KEY.asc`](https://raw.githubusercontent.com/Pulsar-DT/.github/main/SIGNING_KEY.asc)

### Importing the Public Key

```bash
# Direct download from GitHub
curl -fsSL https://raw.githubusercontent.com/Pulsar-DT/.github/main/SIGNING_KEY.asc | gpg --import

# Or via keyserver
gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys F730F798A424A29948F28E1BF886DD850B866AE8
```

### Verifying Release Artifacts

```bash
# Verify checksum manifest and downloaded files
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt

# Or verify an individual signed archive directly (e.g. for downstream packagers)
gpg --verify <artifact>.asc <artifact>

# Verify keyless GitHub build provenance attestation
gh attestation verify <artifact> --owner Pulsar-DT
```

<details>
<summary>ASCII-Armored Public Key (<code>SIGNING_KEY.asc</code>)</summary>

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEayvtnRYJKwYBBAHaRw8BAQdAEv2BEjxRW/fBxHG8FBvRczd129FKrFmG1fnC
rOjbv9i0S1B1bHNhciBEeW5hbWljIFRlY2hub2xvZ2llcyAoUmVsZWFzZSBTaWdu
aW5nKSA8cHVsc2FyZHluYW1pY3RlY2hAZ21haWwuY29tPoiQBBMWCgA4FiEE9zD3
mKQkoplI8o4b+IbdhQuGaugFAmsr7Z0CGwEFCwkIBwIGFQoJCAsCBBYCAwECHgEC
F4AACgkQ+IbdhQuGauhgNAEAkkQhQ9dplAE+YNZvLGBK0KX4WP2+U8vQfwPdrfWP
Lp0BALQ2uG86fxzBaB/DSWvM506Aj9I+Uy2tdwUgjUuNOZYCuDMEayvtnRYJKwYB
BAHaRw8BAQdAGVeNjAEI1WjNfc2ww/y7rqDKUOA2xFdiX0/uuZc6bLKI9QQYFgoA
JhYhBPcw95ikJKKZSPKOG/iG3YULhmroBQJrK+2dAhsCBQkJZgGAAIEJEPiG3YUL
hmrodiAEGRYKAB0WIQQUu3KLOBjuuTC6ekPp2C4wHk4jHwUCayvtnQAKCRDp2C4w
Hk4jH9GcAP9jceR08sz9+1pzPh1/LngWtuC7VbQfWmthDLulajB4/gEAvGpYCeJT
dsMKJ3yYi6HN/TcRqnPTgbJNfBvWL3WLIQ4i6wD+J8HqCMp6SrOzIFWL4t8IUVOF
svTCo5jGX43C68yKmdsA/3OUxEVgYxSiE1OCJnDHj71saGLHjWO497H1RK88Sx8J
=KJoV
-----END PGP PUBLIC KEY BLOCK-----
```

</details>

## Join the Community

Have questions, ideas, or want to follow the development of our upcoming releases? Come hang out with us!

* **Discord:** (Placeholder)
