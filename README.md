# Morrow Next Releases

Public binary feed for Morrow Desktop automatic updates.

Application source and standalone plugin source remain in the private `huytech/morrow-next` repository. This repository stores only GitHub Release metadata and release assets.

## Update Feed

The fixed prerelease tag `desktop-feed` is managed by the release publisher in the private source repository. It may contain:

- `stable.yml`, `develop.yml`, and `nightly.yml`
- Signed Windows installers and blockmaps
- Signed and notarized macOS update ZIPs and blockmaps

Do not edit one metadata file or binary independently. Each channel metadata file must reference assets uploaded in the same release.

Unsigned local builds are never published here and do not contain an automatic-update source.
