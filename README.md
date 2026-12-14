# misb-check

Fail the build when drone video KLV (MISB ST 0601, STANAG 4609) is missing or broken

This repository is the GitHub Marketplace listing for [Mattbusel/misb](https://github.com/Mattbusel/misb). It forwards every input and output to that action unchanged.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Mattbusel/misb-check-action@v1
    with:
      paths: <paths>
```

## Inputs

| Input | Description | Required |
| --- | --- | --- |
| `paths` | Files or directories to check (.ts, .mpg, .m2ts, .klv), space separated | yes |
| `args` | Extra misb-check arguments, for example --strict | no |
| `version` | misb crate version to install | no |

Full documentation: https://github.com/Mattbusel/misb

## Paid tier

UAS Pro: Remote ID fusion, spoofing detection, FAA airspace alerts and MISB KLV repair: https://uas.tensorust.com/?src=gh-marketplace

License: MIT.
