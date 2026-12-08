# Selected evidence

Curated excerpts from the original Apple updater log and final host terminal transcript. Timestamps and unrelated lines are omitted; excerpts are not a continuous log or an automated audit input.

## Original failure

```text
Transfer: Failed preallocation of 6178209792 bytes for /mnt9/cryptex1/current/os.dmg: Unknown error: -1.
Transfer: Failed preallocation due to space. No hope in this succeeding, bailing.
```

## Successful attempt

```text
Variant: Customer Upgrade Install (IPSW)
This restore will update the device without erasing user data.
Declaring Cryptex1,SystemOSSize as 6452 MiB (real size 5892 MiB)
BuildIdentityDict request: Arguments.Variant ABSENT (reply will carry the "Erase" label) ('-'); reply Variant label 'Erase'; identity Info.Variant 'Customer Upgrade Install (IPSW)', RestoreBehavior 'Update'
Sending Cryptex1,SystemOS now (2415919104 bytes)
Sealing System Volume (77)
Got status message
Status: Restore Finished
DONE
```

The final transcript contains seven matching size declarations and seven BuildIdentity diagnostic lines. Owner subsequently reported successful boot, retained WhatsApp login and all data PASS.
