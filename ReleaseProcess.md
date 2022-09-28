# WCMP2 Release Process

## Overview

The WCMP2 is managed in GitHub as a working area upstream of the WMO publication process.
## Release version convention

The convention used is `x.y.z-STAGE-YYYY-MM-DD`, where:
- `x.y.z` is the version (e.g. `2.0.0`)
- `STAGE` is the stage of the document (`DRAFT`, `FINAL`)
- `YYYY-MM-DD` is the year month date of the release

## Steps

The following steps are taken when creating a WCMP2 release:

1. Update release version in `main` branch
- Edit `standard/index.adoc`
  - update the `:version:` tag/marker
- Commit to `main` branch
  - `git commit -m 'update release version x.y.z-STAGE-YYYY-MM-DD' standard/index.adoc`
2. Create release branch
- `git branch x.y.z-STAGE-YYYY-MM-DD-branch`
  - at this point, the branch is ready for WMO Secretariat updates
3. Add any WMO updates
- ensure you are working in the release branch (i.e. `x.y.z-STAGE-YYYY-MM-DD`)
  ```bash
  git commit -am 'WMO Secretariat updates'
  git push origin x.y.z-STAGE-YYYY-MM-DD-branch
  ```
3. Create release tag
- ensure you are working in the release branch (i.e. `x.y.z-STAGE-YYYY-MM-DD`)
  ```bash
  git tag -a x.y.z-STAGE-YYYY-MM-DD -m 'tagging release x.y.z-STAGE-YYYY-MM-DD'
  git push --tags
  ```