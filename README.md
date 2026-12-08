# iPhone Error 100 — data-preserving recovery case study

**Outcome: successful recovery, 8 December 2026.** The owner reported that all checked data and the existing WhatsApp login survived. This is a single-device case study, not a recovery utility or a guarantee of data preservation.

## Case at a glance

| Parameter | Observed value |
|---|---|
| Device | iPhone 11 Pro, 64 GB (iPhone12,3 / d421ap) |
| Initial condition | Nearly full storage; stuck in Recovery Mode after update |
| Original failure | Error 100, Cryptex SystemOS preallocation failure |
| Target firmware | 27.2.1 / 24B156, as recorded in the supplied log |
| Successful host | Ubuntu Live, native patched idevicerestore |
| Selected identity | Customer Upgrade Install (IPSW), Update |
| Declared / original Cryptex size | 6452 / 5892 MiB |
| Outcome | Restore Finished, normal boot, owner-reported data and session retained |

## Documentation

- [Technical case report](CASE-REPORT.md): chronology, configuration and findings.
- [Selected evidence](EVIDENCE.md): curated log excerpts, not complete logs.
- [Safety and limitations](SAFETY.md): risks, unresolved questions and publication boundaries.

## Credits and upstream work

The Cryptex size override approach originates from [3SENN's recovery project](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage). See the [original case discussion (#48)](https://github.com/3SENN/iphone-stuck-in-recovery-full-storage/issues/48) and [idevicerestore issue #734](https://github.com/libimobiledevice/idevicerestore/issues/734). Credit also goes to the libimobiledevice contributors. The device owner performed the tests and made the final decisions, with AI-assisted research, review and tooling development (ChatGPT, Gemini and Claude).

This documentation release does not redistribute upstream code, patches, firmware, raw logs or experimental safety-gate scripts. Upstream licensing has not been independently verified. No new license is asserted over third-party material.
