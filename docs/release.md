# Release verification · Mac 0.12.0, build 29

The [standalone app and handoffs](Integration.md), [Audio Unit v2](AU.md), [VST3](VST3.md), [CLAP](CLAP.md), tools and tests are written in Blood. The seventeen workspace packages build offline with Blood 0.0.23, its matching standard store and the Apple toolchain. See [build 29 results](Build-29.md), [build 28 results](Build-28.md), [build 25 results](Build-25.md), [build 24 results](Build-24.md), [build 23 results](Build-23.md), [build 22 results](Build-22.md), [build 21 results](Build-21.md), [build 18 results](Build-18.md) and [build 15 results and limits](Build-15.md) for native tests, Project Director examples, provider fixtures and host validation. [Build 12](Director-project-checks.md) and [build 11](Studio-010-checks.md) remain available for comparison. [Named AI providers](Director-providers.md) use external clients. Release checks need no provider credentials.

## Decide what to test

For the public-source candidate use [Core checks](../README.md#verify-the-build) with no recording packs. The larger procedure below is private. It assumes both approved local pack directories, an Apple silicon desktop and a fresh output tree. Set `library` to their absolute parent directory. Read [recording editions](Edition-0120.md) and [distribution review](Distribution-0120.md). The internal developer archive and instrument checks are separate from the standalone alpha.

## Build in a private tree

Start at the repository root with the [pinned toolchain on PATH](../README.md#build-the-mac-app). Run these sections in one shell. The snapshot includes local tracked edits and unignored new files. Build before testing so a reused link result cannot omit its map. The SDK path must match the linker maps.

```sh
set -e
project="$PWD"
P="$(mktemp -d /private/tmp/bloodsynth-0120.XXXXXXXX)/Build.noindex"
mkdir -m 700 "$P"
mkdir -m 700 "$P/src" "$P/blood-cache" "$P/maps"
if [ -e .git ]; then
    git ls-files -co --exclude-standard -z |
        while IFS= read -r -d '' file; do
            if [ -f "$file" ] || [ -L "$file" ]; then printf '%s\0' "$file"; fi
        done | tar -c -f - --null -T - | tar -xf - -C "$P/src"
else
    tar -cf - --exclude=./target --exclude=./sound/records12 --exclude=./.blood --exclude=./.toolchain --exclude=.DS_Store . | tar -xf - -C "$P/src"
fi
cd "$P/src"
export BLOOD_CACHE_DIR="$P/blood-cache" BLOOD_OFFLINE=1 BLOOD_DIRECT_LD=0
sdk=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
mkdir -p target
blood --version
blood run --release tools/pack12.blood -- prepare "${library:?Set the local pack directory}/Essential.bspack" "$library/Expansion.bspack"
for entry in audit bloodsynth studio device picture bundle; do
    CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/$entry.map" blood build "$entry.main" --release -o "target/$entry"
    test -s "$P/maps/$entry.map"
done
for entry in device studio bloodsynth; do
    blood build "$entry.main" --release --emit ir -o "target/$entry.ll"
    target/audit --rt-ir "target/$entry.ll"
done
target/audit --maps "$BLOOD_CACHE_DIR" "$sdk" "$P/maps"
```

[Audit](../audit/main.blood) checks the source inventory, manifests and resolved workspace metadata. The twelve maps across three stages must come from the same fresh tree and private cache. The checks admit compiler-generated workspace objects, Blood standard library inputs, linker synthesis and Apple SDK stubs. They also inspect direct links with `otool`. Each plug-in’s own install name is verified separately. The [callback IR check](../audit/README.md) covers the three standalone entries above. These checks trust the local compiler, SDK and system tools.

## Build the three instruments

The Audio Unit host registers the local component for its own process only. The [VST3 guide](VST3.md) includes separate commands for Steinberg’s validator and Tracktion pluginval. These checks leave the plug-ins in the local build directory.

```sh
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/au-host.map" blood build au.main --release -o target/au-host
target/au-host --entry
BLOOD_DIRECT_LD=0 CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/au.dylib.map,target/au-entry.o" blood build au --release --lto off --emit cdylib -o target/au.dylib
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/vst.dylib.map" blood build vst --release --lto off --emit cdylib -o target/vst.dylib
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/vstbundle.map" blood build vst.main --release -o target/vstbundle
target/au-host --bundle
target/vstbundle
cmp target/au.dylib target/Bloodsynth.component/Contents/MacOS/Bloodsynth
cmp target/vst.dylib target/Bloodsynth.vst3/Contents/MacOS/Bloodsynth
for plugin in target/Bloodsynth.component target/Bloodsynth.vst3; do
    plutil -lint "$plugin/Contents/Info.plist"
    codesign --force --sign - "$plugin"
    codesign --verify --strict "$plugin"
done
target/au-host --cold
target/au-host --check
target/audit --plugins "$BLOOD_CACHE_DIR" "$sdk" "$P/maps"
target/au-host --editor
target/vstbundle --editor-check
export BLOOD_DIRECT_LD=0
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/clapbundle.map" blood build clap.main --release -o target/clapbundle
target/clapbundle --entry
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$P/maps/clap.dylib.map,target/clap-entry.o,-exported_symbol,_clap_entry" blood build clap --release --lto off --emit cdylib -o target/clap.dylib
target/clapbundle --bundle
codesign --force --sign - target/Bloodsynth.clap
codesign --verify --strict target/Bloodsynth.clap
target/clapbundle --editor-check
target/audit --clap "$BLOOD_CACHE_DIR" "$sdk" "$P/maps"
```

## Verify the app

Use a logged-in Mac desktop for the window checks. Bundling rewrites source links for offline reading. Inspect the lint output even when the command succeeds. Preserve the reference fixture on any mismatch.

```sh
blood check
blood lint
blood test --engine native
blood test --engine native --release
target/bundle
app=target/Bloodsynth.app/Contents
plutil -lint "$app/Info.plist"
cmp target/bloodsynth "$app/MacOS/Bloodsynth"
"$app/MacOS/Bloodsynth" --smoke
"$app/MacOS/Bloodsynth" --director-check
for guide in "$app"/Resources/Help/*.md; do
    test -s "$guide"
done
test "$(find "$app/Resources/Help" -name '*.md' | wc -l)" -eq 85
diff -qr docs/licenses/field "$app/Resources/Licenses/Field"
diff -qr docs/licenses/library "$app/Resources/Licenses/Library"
diff -qr fixtures/Director "$app/Resources/fixtures/Director"
diff -qr fixtures/Director090 "$app/Resources/fixtures/Director090"
diff -qr fixtures/Director0100 "$app/Resources/fixtures/Director0100"
test -s "$app/Resources/Help/Director-project.md"
test -s "$app/Resources/Help/Director-operations.md"
target/studio --window-check
target/studio --workspace-check
target/studio --bench-check > target/trials.json
cmp fixtures/listening.json target/trials.json
target/picture
target/bloodsynth proof
target/bloodsynth forge check
target/bloodsynth endurance 120
target/bloodsynth project example target/Glasshouse.bloodstudio
target/bloodsynth project check target/Glasshouse.bloodstudio
target/bloodsynth project bounce target/Glasshouse.bloodstudio target/Prints
target/bloodsynth analyze target/Prints/Finish.wav --strict
target/bloodsynth game verify target/Prints/Game
target/audit target/bloodsynth target/bundle target/studio target/device target/picture target/audit "$app/MacOS/Bloodsynth"
```

## Verify Project Director

The following checks run offline. Each recipe starts from the same Glasshouse file. Verify the generated project, compare the preview with its master and replay the saved plan. Use the [Bloodshot preflight records and game results](Preview-0100.md) when checking film delivery separately.

```sh
instrument="$PWD/target/bloodsynth"
base=target/Glasshouse.bloodstudio
mkdir target/Director
"$instrument" director project guide > target/Director/Guide.txt
"$instrument" director project inspect "$base" > target/Director/Inspection.txt
shasum -a 256 "$base" > target/Director/original.sha256
for name in PressureGlass FreightLift NightWing; do
    out="target/Director/$name"
    "$instrument" director project run "$base" "$out" --plan "fixtures/Director/$name.json" --bounce
    "$instrument" project check "$out/1/Project.bloodstudio"
    "$instrument" analyze "$out/1/Preview.wav" --strict
    "$instrument" game verify "$out/1/Prints/Game"
    master=Finish
    if [ "$name" = FreightLift ]; then master=Mix; fi
    cmp "$out/1/Preview.wav" "$out/1/Prints/$master.wav"
    "$instrument" director project run "$base" "$out/Replay" --plan "$out/1/Plan.json"
    cmp "$out/1/Project.bloodstudio" "$out/Replay/1/Project.bloodstudio"
    cmp "$out/1/Preview.wav" "$out/Replay/1/Preview.wav"
done
shasum -a 256 -c target/Director/original.sha256
```

The [Rack stress check](../device/rack_check.blood) needs an available default output. It alternates two synthetic loop lengths across 48 replacements on a single muted output unit.

```sh
target/device --rack-check
```

## Package the local developer ZIP

This recipe creates a self-contained test package using files from this build. The private developer archive also includes the live Director cathedral and rain examples, Sunken Cathedral, Under the Ice, a Sound DNA sample and exported film and game projects. Those additional demos live outside the repository. The app uses an ad hoc signature for local testing. It has no Developer ID signature or notarization.

```sh
stage="$P/archive"
zip="$P/src/target/Bloodsynth-0.12.0-Mac.zip"
mkdir -p "$stage/Plug-Ins" "$stage/Examples" "$P/unpacked"
ditto target/Bloodsynth.app "$stage/Bloodsynth.app"
codesign --force --sign - "$stage/Bloodsynth.app"
for plugin in Bloodsynth.component Bloodsynth.vst3 Bloodsynth.clap; do
    ditto "target/$plugin" "$stage/Plug-Ins/$plugin"
done
ditto target/Bloodsynth.vst3/Contents/Resources/Presets "$stage/Presets"
ditto target/Bloodsynth.app/Contents/Resources/Help "$stage"
cp CHANGELOG.md LICENSE "$stage/"
sed -i '' 's|\.\./fixtures/Director/|Examples/Director/|g' "$stage/Director-operations.md"
sed -i '' 's|\.\./Licenses/|Bloodsynth.app/Contents/Resources/Licenses/|g' "$stage/Analysis.md"
ditto fixtures/Director "$stage/Examples/Director"
ditto fixtures/Director090 "$stage/Examples/Director090"
ditto fixtures/Director0100 "$stage/Examples/Director0100"
for name in PressureGlass FreightLift NightWing; do
    cp "target/Director/$name/1/Project.bloodstudio" "$stage/Examples/Director/$name.bloodstudio"
    cp "target/Director/$name/1/Preview.wav" "$stage/Examples/Director/$name.wav"
done
cp target/Glasshouse.bloodstudio "$stage/Examples/"
cp target/Prints/Finish.wav "$stage/Examples/Glasshouse.wav"
(cd "$stage/Examples" && "$instrument" analyze Glasshouse.wav --strict --spectrogram Glasshouse.png > Glasshouse.json)
ditto -c -k --norsrc --noextattr --noacl "$stage" "$zip"
ditto -x -k "$zip" "$P/unpacked"
cmp LICENSE "$P/unpacked/LICENSE"
for item in Bloodsynth.app Plug-Ins/Bloodsynth.component Plug-Ins/Bloodsynth.vst3 Plug-Ins/Bloodsynth.clap; do
    codesign --verify --strict "$P/unpacked/$item"
    cmp LICENSE "$P/unpacked/$item/Contents/Resources/Licenses/Bloodsynth/LICENSE"
    diff -qr docs/licenses/blood "$P/unpacked/$item/Contents/Resources/Licenses/Blood"
done
packed="$P/unpacked/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$packed" --smoke
"$packed" --director-check
for name in PressureGlass FreightLift NightWing; do
    "$packed" project check "$P/unpacked/Examples/Director/$name.bloodstudio"
    cmp "target/Director/$name/1/Preview.wav" "$P/unpacked/Examples/Director/$name.wav"
done
"$packed" project bounce "$P/unpacked/Examples/Glasshouse.bloodstudio" target/unpacked-print
diff -qr target/Prints target/unpacked-print
target/bloodsynth game verify target/unpacked-print/Game
shasum -a 256 "$zip"
```

## Separate device checks

The [G1 device qualification](G1.md) requires an accessible default output. To repeat the separate window stress test, run the following on a logged-in desktop. It forces zero output, uses local input values, drives 210 UI updates and closes its own window. No volume, hardware period or routing changes are requested.

```sh
target/device --matrix > target/before.csv
target/device --muted-instrument
target/device --history-fixture
target/device --history-check > target/history.csv
target/device --history-soak > target/soak.csv
target/studio --recall-check write target/Keeps > target/commit.csv
target/studio --recall-check read target/Keeps > target/reopen.csv
target/device --restarts 100 > target/restart-final.csv
target/studio --stress > target/stress.csv
target/device --matrix > target/after.csv
cmp target/before.csv target/after.csv
```

## License inventory and operating-system boundary

| Component | Source and treatment |
| --- | --- |
| Bloodsynth | The [MIT license](../LICENSE) covers the original code, tools and tests. The packagers include the license inside the app and each plug-in. The developer ZIP also includes a copy at its root. |
| Blood compiler and standard library | Pinned [upstream revision](https://github.com/anomalyco/blood/tree/f3fc22cb0beab5bef698feaf274a7d472deb61af). [MIT terms](licenses/blood/LICENSE), [Unicode license](licenses/blood/UNICODE-LICENSE.txt) and [complete supplied third-party notices](licenses/blood/THIRD-PARTY-NOTICES.md) are copied from the matching toolchain into the source distribution and the developer bundle. The notices cover the toolchain as a whole. The compiler and cache are excluded. |
| Blood audio | [pkg/audio](../pkg/audio) mirrors the Blood source tree at the compiler revision above, including its DSP, SFX and tests. The build resolves both audio packages locally. |
| Field recordings | Executables built with recording packs include compressed performances. Preserve [FoleySet attribution and selection limits](licenses/field/Record.md), [FSD50K attribution](licenses/field/Archive.md) and [the original evidence](licenses/field/Evidence.csv). Include [the expanded credits](licenses/field/Extended.md) and [the additional measurements](licenses/field/Evidence10.csv). No grant of rights in third-party recordings follows from the code licence. Keep this preview private. |
| Earlier models | The [library notices](licenses/library/Credits.md) include the sources and licences for the 0.7 models. Keep the complete directory with the application. |
| Bloodshot | [MIT terms](licenses/bloodshot/LICENSE) from revision `77da20a60cdfb62350a8d5d530d8c4bfa17f0304`. [pkg/cinema](../pkg/cinema) adapts the audio, time, analysis and verification code to a standalone package. No editor, movie assets or reference recordings are shipped. |
| Apple platform | System-provided libSystem, libobjc, AppKit, Foundation, CoreFoundation, CoreGraphics, CoreMIDI, CoreAudio, AudioToolbox, ImageIO, CoreMedia, CoreVideo and AVFoundation across the tools. No frameworks or system fonts are bundled. Native declarations are inside the relevant Blood packages. |
| Fixtures | Original numeric traces, generated PCM, image/AVC test vectors and local measurements only. No external songs, footage or sample packs. |
| Optional account tools | OpenCode v2 handles named provider connections. Claude also uses Claude Code. Both are separately installed executables. The bundle contains the [setup guide](Director-providers.md) and ships without these clients, account history or credentials. |
| External verification | The Apple linker and `otool` supply object and image provenance. The Steinberg validator and Tracktion pluginval check VST3 externally. `malloc_history` was applied to the dedicated muted probe. The picture fixture was independently cross-checked with ffprobe. These tools are excluded from the app. |

## Tracked production issue RT-01

**Resolved locally for the production output entry on the pinned compiler.** See the [entry, native traces, controls and repeatable IR check](RT-01.md). Retest both the returning call graph and fresh threads when changing the renderer, compiler or platform. The [G1 playback, input and timing checks](G1.md) have independent acceptance criteria.
