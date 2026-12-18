# HoneySSL

**A focused TLS and cryptography toolkit built from the OpenSSL codebase.**

HoneySSL is a customized OpenSSL-derived project focused on a deliberately
curated build configuration. It retains the upstream project's core
cryptographic library and secure-communications architecture while removing
selected legacy algorithm build directories and excluding the demos directory
from the top-level build.

> **Project status:** HoneySSL is a modified OpenSSL codebase, not a
> cryptographic implementation written from scratch. Its capabilities,
> compatibility, and security properties depend on the source revision,
> configuration, providers, and build options in use.

---

## What HoneySSL provides

HoneySSL inherits the main components of its OpenSSL foundation:

| Component | Purpose |
| --- | --- |
| **libssl** | TLS, DTLS, and QUIC protocol implementation |
| **libcrypto** | General-purpose cryptographic primitives and supporting APIs |
| **OpenSSL command-line application** | Command-line utilities for keys, certificates, digests, encryption, and protocol testing |

The upstream codebase includes support for TLS up to TLS 1.3, DTLS up to
DTLS 1.3, and QUIC version 1. Actual availability depends on the selected
configuration and enabled components.

## HoneySSL build profile

HoneySSL applies a narrower build configuration than an unmodified upstream
checkout.

### Excluded legacy algorithm directories

The following entries have been removed from the crypto `SUBDIRS` build list:

- MD2
- MD4
- MDC2
- RIPEMD
- Whirlpool
- DES
- RC2
- RC4
- RC5
- IDEA
- Blowfish (BF)
- CAST
- SEED
- MD5

This is a build-system change. It does **not** mean the corresponding source
files have been erased from the repository, nor does it alone prove that every
related implementation or provider entry is unavailable in every build.

### Demos excluded

The top-level build no longer adds the `demos` directory. The test directory
remains separately controlled by the existing tests build option.

## Getting the source

Clone the HoneySSL repository:

```sh
git clone https://github.com/NathenGitDev/HoneySSL.git
cd HoneySSL
```

HoneySSL is distributed here as source code. No prebuilt binary package is
documented by this repository.

## Building

HoneySSL follows the build system and platform requirements of its OpenSSL
codebase. Start with the repository's [INSTALL.md](INSTALL.md) for the
supported configuration, build, and installation process.

Platform-specific notes:

- [Windows](NOTES-WINDOWS.md)
- [Unix-like systems](NOTES-UNIX.md)
- [Android](NOTES-ANDROID.md)
- [OpenVMS](NOTES-VMS.md)
- [DOS with DJGPP](NOTES-DJGPP.md)

The build configuration can affect which algorithms and features are
available. Review the generated configuration and build output rather than
assuming every upstream feature is enabled.

## Documentation

HoneySSL retains much of the upstream documentation. These references explain
the underlying architecture and inherited functionality:

- [QUIC implementation](README-QUIC.md)
- [Provider architecture](README-PROVIDERS.md)
- [FIPS module documentation](README-FIPS.md)
- [Upstream OpenSSL documentation](https://docs.openssl.org/)

Upstream documentation describes the OpenSSL project generally; it should not
be read as a guarantee that every documented feature is enabled in HoneySSL.

## Compatibility and security

HoneySSL inherits a substantial amount of code and design from OpenSSL.
Changes to the build configuration can affect compatibility with applications
that expect particular algorithms or providers.

- Do not assume a disabled build directory has been physically removed.
- Verify the algorithms and providers available in your actual build.
- Keep the source revision and build configuration documented.
- Do not treat removal of legacy algorithms as a substitute for security
  review, testing, or correct application-level cryptographic design.

HoneySSL should undergo its own build, interoperability, and security testing
before being used in production environments.

## Contributing

Changes and improvements specific to HoneySSL should be made in this
repository. Please review [CONTRIBUTING.md](CONTRIBUTING.md) before submitting
a contribution.

## License and upstream acknowledgements

HoneySSL is based on the OpenSSL project and retains its upstream licensing
and attribution requirements. Review [LICENSE.txt](LICENSE.txt) before using,
modifying, or redistributing this code.

The inherited source includes contributions from the OpenSSL Project Authors
and the original SSLeay authors, Eric A. Young and Tim J. Hudson. HoneySSL is
not an official OpenSSL project or release.

For details about the upstream project, visit
[openssl.org](https://www.openssl.org/) and the
[OpenSSL source repository](https://github.com/openssl/openssl).
