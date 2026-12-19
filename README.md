# misb-check

Validate a transport stream or compare raw MISB ST 0601 KLV before and after an encoder change.

Omit `mode` to keep the original behavior. Set `mode: compare` for the new workflow below.

## MISB ST 0601 KLV regression

Replace both sample flags with raw KLV file paths. The check fails if packet counts change, the baseline is invalid or findings increase for a code.

Copy [this runnable workflow](https://github.com/Mattbusel/misb-check-action/blob/v1.1.1/examples/klv-regression.yml) into `.github/workflows/klv-regression.yml` on your default branch. Select **Run workflow** in Actions. This mode verifies the Linux x64 binary against a pinned SHA-256 and runs without an API key. Remove the upload step before using private data.

```yaml
name: MISB ST 0601 KLV regression
on: [workflow_dispatch]
permissions:
  contents: read
jobs:
  klv-regression:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
        with:
          persist-credentials: false
      - uses: Mattbusel/misb-check-action@v1.1.1
        id: check
        with:
          mode: compare
          baseline: '--sample'
          candidate: '--sample'
      - name: Save CSV
        if: always() && steps.check.outputs.report != ''
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
        with:
          name: klv-regression
          path: ${{ steps.check.outputs.report }}
          retention-days: 3
```

[Run locally on Windows or Linux](https://github.com/Mattbusel/misb#prebuilt-cli) · [Source and fixtures](https://github.com/Mattbusel/misb/tree/19ab4192228f9ad93d0b39fc6f51e3e7decacc23)

## Default check

```yaml
steps:
  - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
  - uses: Mattbusel/misb-check-action@v1.1.1
    with:
      paths: recordings/
```

## Default inputs

| Input | Description | Required |
| --- | --- | --- |
| `paths` | Files or directories to check (.ts, .mpg, .m2ts, .klv), space separated | no |
| `args` | Extra misb-check arguments, for example --strict | no |
| `version` | misb crate version to install | no |

Full documentation: https://github.com/Mattbusel/misb

## Investigate a failed check

Run `misb-check --format json after.klv > findings.json` locally on the affected file. [Open findings.json for free](https://uas.tensorust.com/repair-evidence) to group errors and warnings in your browser. Use the CLI JSON here, not the regression comparison artifact.

If you need to document a repair, [use a Pro or Fleet key](https://uas.tensorust.com/repair-evidence#repair) to upload an approved source file up to 2 MB. Download the repaired KLV and a JSON comparison with packet counts, remaining issues and file hashes. The Action does not submit recordings for repair.

[Review UAS Pro at $149/month](https://uas.tensorust.com/api/checkout?plan=pro&channel=action-marketplace-misb&context=misb-repair).

License: MIT.
