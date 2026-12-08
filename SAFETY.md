# Safety and limitations

This is historical documentation, not an executable recovery guide. The override of 6452 MiB was specific to one device and one firmware build. Do not copy that number blindly, assume the firmware remains signed, or retry automatically. An update can fail or remove data even when erase mode is not selected. An existing authenticated app session may be lost permanently if the account cannot be reauthenticated.

Prefer verified backups and supported recovery options. Where irreplaceable data is at risk, consult a qualified recovery specialist before further writes. Do not treat a synthetic test suite, a safety gate, or an aggregate storage figure as proof that app data is protected.

The precise reason earlier RestoreOS boots failed and the precise cleanup behavior remain unresolved. The final automated audit has not been verified. This release intentionally excludes executable scripts, raw logs, firmware, device identifiers, authentication material and private screenshots. Upstream source and patch licensing has not been independently checked; refer to the original projects rather than redistributing their code here.
