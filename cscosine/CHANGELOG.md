# Changelog of the cscosine fork of fmt

## v12.2.1-cs.2 (to tag once third_party_base_libs has built it)

- Our changes as a clean stack on upstream `12.2.1`: the csCMake presets, the Xcode test fix. The build is the same as
  cs.1.
- `run-msbuild.bat` (Visual Studio generators) written in the build folder, no longer in the source.
- Upstream's `.github/` and `.gitignore` back as they are (Actions disabled on the repository instead).
- `cscosine/README.md`, this file.

## v12.2.1-cs.1

- Upstream 12.2.1, csCMake presets (macOS deployment target 13.3), the Xcode test fix. The commit
  third_party_base_libs `v0.1.0-rc8` was built from (and the history of the fork before the clean stack).
