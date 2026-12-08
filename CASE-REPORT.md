# Technical case report — v1.0.0

## 1. Problem and evidence

The owner reported approximately 63 of 64 GB occupied before an attempted update. Apple Devices on Windows subsequently failed, leaving the phone in Recovery Mode. The important repeated failure was Error 100 during Cryptex SystemOS installation. The original updater log explicitly reports a failed preallocation of 6,178,209,792 bytes and insufficient space. This supports a storage-allocation failure, not a diagnosis of damaged NAND.

The priority was to retain user data and an authenticated messaging session. A factory reset was not an acceptable first-line solution.

## 2. Investigation timeline

- 5 December: patched Windows and native Ubuntu attempts failed to enter RestoreOS. The exact cause was not established.
- 6 December: a diagnostic-only host run entered RestoreOS successfully, using native Ubuntu and foreground usbmuxd. It did not initiate the host restore operation. This was not proof of zero device-side writes.
- 8 December: a fresh Ubuntu Live session used the pinned source configuration and a single explicitly authorized update attempt. Preflight checked the build identity, patch configuration, persistent logging, USB stability and power. The phone entered RestoreOS and completed the update.
- After completion, the phone displayed another progress bar and then Hello. The owner confirmed normal access, retained WhatsApp login, and subsequently reported all data passed inspection.

## 3. Successful configuration

- idevicerestore base commit `60192e9`; binary reported `1.0.0-276-g60192e9-dirty`.
- libirecovery `1.4.0-10-gd767ca5`; libtatsu `1.0.5`.
- Patch 0001: Cryptex size declaration override; 0002: diagnostics; 0003: IMG4 error propagation; 0005: diagnostic logging. Experimental ordering patch 0004 was not applied.
- Upgrade identity selected; host reported `FLAG_ERASE=0`. The original declared size was 5892 MiB; the override was 6452 MiB, a difference of 560 MiB. This is not a measurement of storage freed.
- The host reported a Cryptex transfer of 2,415,919,104 bytes, then sealing of the system volume and successful completion.

## 4. Interpretation

The override changes the declared Cryptex size in the build identity, with the intention of prompting additional space management by RestoreOS. The actual cleanup scope and amount of storage reclaimed were not measured. The successful run is consistent with overcoming the earlier allocation failure, but multiple host changes were made during the investigation, so causal isolation is incomplete.

Seven BuildIdentityDict requests were observed, all with the same size declaration. The fallback reply label was `Erase` despite the selected Upgrade/Update identity. StartRestore also reported `CreateFilesystemPartitions=1`. The internal semantics of these options are not fully established. Neither the host's update flag nor successful completion alone proves preservation of every file.

## 5. Outcome and evidence strength

Host completion is supported by the supplied terminal transcript. Normal boot, WhatsApp session retention and all-data PASS are owner-reported observations. No independent byte-for-byte comparison or forensic integrity assessment was performed. No loss was reported by the owner. The result is one successful case, not a measured success rate.

## 6. Tooling status

The v3 gate was a case-specific, single-attempt workflow. Its bundled test report describes synthetic and mutation tests and explicitly lists untested real-device behavior. The final transcript demonstrates that the interactive preflight passed and a real update completed. A final automated audit result is not available for this report. Inspection of the bundled auditor shows that it accepts multiple BuildIdentity audit lines and checks each identity; repeated requests alone are not an established parser defect. Compatibility with real diagnostic clock resets and complete log formatting still requires validation. No safety certification is claimed.
