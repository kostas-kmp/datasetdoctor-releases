# DatasetDoctor 1.9.0 Stable

DatasetDoctor is a local-first forensic auditing and repair system for supervised tabular classification datasets and experimental design.

## What's new
- Account sign-in with email/password, Google or GitHub, using the system browser for social sign-in.
- Secure Windows session persistence and restoration.
- Account-synchronized theme preferences and saved Dataset Contracts.
- Desktop installation registration with a random identifier, without hardware fingerprinting.
- Redesigned sign-in interface and corrected dark/light theme uploader contrast.
- Improved update-version comparison and manifest encoding.
- The validated 1.8.7 analytical engine and analysis-cache semantics are unchanged.

## Privacy and platform
Windows 10/11, 64-bit. Account sign-in is required for the workspace. Raw datasets and analysis results remain local; account information, preferences and saved contract definitions may be stored in Supabase. See the [privacy documentation](https://kostas-kmp.github.io/datasetdoctor-releases/privacy.html).

## Validation and updates
92 automated tests passed. The stable Windows build, clean-install smoke test and manual desktop checks passed. Update detection, download, checksum verification and installer hand-off were tested from the 1.8.7 portable client. An in-place migration from a previously installed 1.8.7 application was not separately tested; back up important local projects and reports before upgrading.

Download the Windows installer or portable ZIP below and verify the corresponding SHA-256 using the checksum asset.

Validated scope: supervised tabular classification dataset and experiment auditing. Findings are diagnostic evidence, not formal certification.
