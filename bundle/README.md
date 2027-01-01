# Bloodsynth macOS bundle

For one package with separate Studio, Audio Unit, VST3 and CLAP choices, follow [the installer build](../docs/Installer.md#make-a-development-installer) in a fresh checkout. The commands below build Studio alone.

Run these commands from the repository root using the [pinned Blood toolchain](../README.md).

```sh
mkdir -p target
blood build bloodsynth.main --release -o target/bloodsynth
blood build bundle.main --release -o target/bundle
target/bundle
```

The packager copies the app executable, writes `Contents/Resources/Bloodsynth.icns` and points `CFBundleIconFile` at that resource. The packager copies the [Bloodsynth MIT license](../LICENSE), [Blood notices](../docs/licenses/blood) and [Bloodshot license](../docs/licenses/bloodshot/LICENSE) into `Contents/Resources/Licenses`. The identifier remains `local.bloodsynth.studio`. This is a local developer bundle without distribution signing or notarization.

## Help and optional clients

The 0.1.0 bundle (build 13) includes 25 Markdown guides in `Contents/Resources/Help`. Start with [First session](../docs/Start.md), [Studio](../docs/Studio.md), [Project Director](../docs/Director-project.md) or the [cue editor](../docs/Director.md). The [operations guide](../docs/Director-operations.md) covers the 78 project commands. The packager includes the three JSON plans, preserves links between guides and names source-only files. The [release procedure](../docs/release.md) adds editable examples for the ZIP. Director includes guides for [local directions](../docs/Director-language.md), [account connections](../docs/Director-providers.md) and the [audio API](../docs/Director-model.md). Run `target/bundle` after changing a bundled guide. Recreate any signed package after updating its resources.

Local sound design works without an account. OpenCode v2 and Claude Code are optional external installations. The packager copies neither client nor any credentials.

## Artwork

[art.blood](art.blood) draws Fold, a vermilion disc with a single tapered wave cut out of it. The disc spans 864 of 1024 units. Both the wave and the space around the disc are transparent. The 16 and 32 pixel versions widen the wave for small displays. The packager supersamples the silhouette and keeps partially transparent pixels vermilion to avoid a dark fringe.

[icon.blood](icon.blood) packages 16, 32, 128, 256 and 512 points at both 1× and 2×. The two smallest 1× entries use classic planar color and separate alpha masks. The other entries contain sRGB PNGs generated with Blood’s standard compression and checksum routines. The 1024-pixel PNG is also bundled as `Bloodsynth-Dock.png`. On launch the standalone app gives AppKit this image directly so the Dock can show the transparent cutout. Finder can still add its own background to the file icon. The artwork lives in source. The packager needs no image files, host graphics calls or external conversion commands.

## Verification

```sh
blood test bundle/ --engine native
plutil -lint target/Bloodsynth.app/Contents/Info.plist
cmp LICENSE target/Bloodsynth.app/Contents/Resources/Licenses/Bloodsynth/LICENSE
target/Bloodsynth.app/Contents/MacOS/Bloodsynth --smoke
iconutil -c iconset target/Bloodsynth.app/Contents/Resources/Bloodsynth.icns -o target/preview.iconset
```

The last command is an optional independent decoder check. Inspect the ten extracted images at actual size. The native tests check the resource name, stable identifier, transparent surround and wave, the two red lobes at every size, ICNS entries, masks, PNG dimensions, checksums and inflated scanline lengths.
