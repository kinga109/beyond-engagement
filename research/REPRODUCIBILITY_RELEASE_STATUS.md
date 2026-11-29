# Reproducibility Release Status

Last checked: 2026-11-29

## Public raw archive release

The V5-series archive release is publicly published:
- Release: https://github.com/kinga109/beyond-engagement/releases/tag/research-archives-2026-11-27
- Tag: `research-archives-2026-11-27`
- Published: 2026-11-27
- Assets: 33 total — 31 original V5-series ZIP packages, one SHA-256 source manifest, and one PowerShell verification script.
- The 31 ZIP packages cover V5.5 and V5.7–V5.30. The package count is not a count of independent experiments; the collection includes audit, calibration-pilot and milestone-bundle material.

## Source and upload digest checks

- The 31 local source ZIPs were previously verified against the source SHA-256 manifest and passed ZIP archive integrity checks.
- GitHub's release API reports a SHA-256 digest for each uploaded release asset.
- On 2026-11-29, all 31 GitHub-reported ZIP asset digests were compared with the 31 source-manifest entries: 31/31 matched, with no missing or unexpected ZIP asset names.
- This is a server-reported upload-digest comparison. It is not a substitute for separately downloading the public assets and calculating SHA-256 on the downloaded bytes.
- Independent separate-download verification remains pending until the public assets have been downloaded into a fresh folder and checked with `Verify-BE-Downloads.ps1`.

## Archive scope caveats

- V5.5 is a reconstructed analysis package, not the original raw workspace.
- No V5.6 ZIP was located in the available project-library inventory.
- Some packages are supporting audits, calibration pilots or milestone bundles, rather than standalone experiments.
- Consult the archive inventory and reproduction-readiness matrix before deciding what can be rerun.

## Reproduction documentation

`REPRODUCING_V5_26_TO_V5_30.md` provides provisional commands and core dependency guidance for V5.26–V5.30. It is not a complete reproduction guide for all 31 packages.

Outstanding work:
- inspect every archive's README, runner, imports and embedded dependency specifications;
- pin exact dependencies per runnable milestone where recoverable;
- document packages that lack standalone runners;
- run clean-environment reproductions and record exact commands, versions, outputs and failures.

A successful computational rerun establishes reproducibility only in the documented environment. These are synthetic offline experiments, not real teen data, human evaluation or production-platform evidence.

## Release checklist

- [x] Identify 31 V5-series ZIP packages in the available project library
- [x] Preserve original ZIP bytes and verify local ZIP integrity
- [x] Calculate source SHA-256 checksums for all 31 packages
- [x] Publish the 31 original ZIPs as public GitHub Release assets
- [x] Publish a source checksum manifest and PowerShell verification script as release assets
- [x] Compare GitHub-reported SHA-256 asset digests with all 31 source-manifest entries (31/31 matched)
- [ ] Separately download all 31 public assets and hash the downloaded bytes
- [ ] Complete per-package dependency pins and clean-environment reproduction records
- [ ] Send the final release link and verified-download status to the six invited reviewers
- [ ] Record substantive expert responses, declines and criticisms if received
- [ ] Publish the independent-review findings report after actual feedback is received
- [ ] Publish a change log tied to actual reviewer feedback and resulting commits

## Reviewer response boundary

Six invitations were sent on 2026-11-23. The latest Gmail check on 2026-11-29 found only the previously received automatic acknowledgement from Prof. Alexis Hiniker. It is not a substantive review or project-specific decline. No substantive criticism or explicit decline has been confirmed. Weekly response monitoring remains enabled.
