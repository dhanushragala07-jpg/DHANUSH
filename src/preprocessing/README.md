# Audio preprocessing

This module will prepare Telugu audio and transcript pairs for ASR training.

Planned responsibilities:

1. Inspect audio files and verify readable formats.
2. Check sample rates, channel counts, and durations.
3. Convert audio to a consistent format only when required by the selected model.
4. Validate transcript files and required metadata.
5. Create reproducible train, validation, and test manifests.
6. Preserve dialect labels (Telangana, Coastal Andhra, Rayalaseema) where the source dataset provides them.
7. Log invalid or missing files rather than silently dropping them.

## Current status

Documentation only. Preprocessing code will be added after the dataset format and licence are confirmed.
