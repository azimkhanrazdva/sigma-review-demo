# sigma-review-demo

What [sigma-review](https://github.com/azimkhanrazdva/sigma-review) looks like in a repository with
[Sigma](https://github.com/SigmaHQ/sigma) rules. Two rules, one [workflow](.github/workflows/sigma-review.yml), and one
[open pull request](https://github.com/azimkhanrazdva/sigma-review-demo/pull/1) with three mistakes:

- an exclusion for an updater, which any attacker can write into the command line
- `excel.exe` dropped from a list
- a second rule for certutil that the first one already contains

The comment under the pull request is written by the Action, and the check stays red until the mistakes are repaired.
The pull request is meant to stay open.

Apache-2.0
