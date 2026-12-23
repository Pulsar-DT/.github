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

- **Primary Key Fingerprint:** `6661 0A5C 4318 7CAA E2A0 545D DD8C 0255 C893 0B4A`
- **Compact Fingerprint (for `validpgpkeys`):** `66610A5C43187CAAE2A0545DDD8C0255C8930B4A`
- **Public Key File:** [`SIGNING_KEY.asc`](https://raw.githubusercontent.com/Pulsar-DT/.github/main/SIGNING_KEY.asc)

### Importing the Public Key

```bash
# Direct download from GitHub
curl -fsSL https://raw.githubusercontent.com/Pulsar-DT/.github/main/SIGNING_KEY.asc | gpg --import

# Or via keyserver
gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys 66610A5C43187CAAE2A0545DDD8C0255C8930B4A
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

mDMEayvsLxYJKwYBBAHaRw8BAQdA7RzNJ4QOkRti4VQPkGPe55Ltb2M/iSLKBLDS
89/ARCW0RFB1bHNhciBEeW5hbWljIFRlY2hub2xvZ2llcyAoUmVsZWFzZSBTaWdu
aW5nKSA8dHJhdmlzQGdlaXNpbmdlci5kZXY+iJAEExYKADgWIQRmYQpcQxh8quKg
VF3djAJVyJMLSgUCayvsLwIbAQULCQgHAgYVCgkICwIEFgIDAQIeAQIXgAAKCRDd
jAJVyJMLShwTAQDnyII8VzTYBTlE/WnQ/nTFkP5ZI1KfnawQCOnrRuXf+wEAz7hm
LEsOA1typFt7L2k4lZFbzFECvPYquMewRzvYDQu4MwRrK+wwFgkrBgEEAdpHDwEB
B0CClTQauNJuDQEfYILQpDR6SdHm+4Xz+7jjJ1wAIZSSaoj1BBgWCgAmFiEEZmEK
XEMYfKrioFRd3YwCVciTC0oFAmsr7DACGwIFCQlmAYAAgQkQ3YwCVciTC0p2IAQZ
FgoAHRYhBJc31/dlSiGxwRfUT41VI7F6jn5RBQJrK+wwAAoJEI1VI7F6jn5RPKIB
APttDgb7hhIEc+wiTYkeCrUCfc8clgGfmkcmMrS10CqIAQDf8HfYtx/mJcoXL3U4
kAxg2ozwoCE3b47wE6CHb1IGA+J7AQCxQbpu+prRiwwm/is69hiUpT4eu9tirQ8i
nxRsLJeCpAEA5ckloDzFhFQJsBxOx0WUSeVGwtmXGya8g5HJHuC79AI=
=bE1/
-----END PGP PUBLIC KEY BLOCK-----
```

</details>

## Join the Community

Have questions, ideas, or want to follow the development of our upcoming releases? Come hang out with us!

* **Discord:** (Placeholder)
