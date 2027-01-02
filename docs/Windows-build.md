# Build Bloodsynth for Windows x64

Use the repository root in an x64 Visual Studio developer PowerShell with the Windows SDK and LLVM 20 (clang, lld-link and llvm-lib) on PATH. Keep the NTFS cache outside the repository. Start with an empty target directory so the installer only picks up files from this build.

## Moving between Mac and PC

Use separate native checkouts. Push a focused branch from the machine that owns the edit. Confirm the commit with `git rev-parse HEAD`, then fast-forward a clean checkout on the other machine. Keep `target`, the compiler and recording banks local. Back up sessions separately and use a copy for round-trip tests.

[Windows Core](../.github/workflows/windows-core.yml) builds the standalone and both plug-in formats, runs the source audit and checks both ends of the Rack on pull requests. A manual run also exercises all 1,708 slots and finishes. [Mac Core](../.github/workflows/mac-core.yml) runs separately. Both builds need to pass on the same commit. Test actual host scanning, save and recall, external MIDI and output switching before promoting a preview.

## Toolchain

Save the [Blood 0.0.23 Windows archive](https://github.com/anomalyco/blood/releases/download/v0.0.23/blood-0.0.23-windows-x86_64.zip) as `.toolchain/blood.zip` and the [UCRT64 GCC atomic runtime](https://repo.msys2.org/mingw/ucrt64/mingw-w64-ucrt-x86_64-libatomic-16.2.0-9-any.pkg.tar.zst) as `.toolchain/atomic.tar.zst`. Check SHA-256 before extracting. The Windows host interfaces link statically against the eight-byte atomic operations.

| Archive | SHA-256 |
| --- | --- |
| blood.zip | `5db3eb5c56217271f373b0000e5e6f8943a2eb22bf043af9d9da8aa95a2869dc` |
| atomic.tar.zst | `3ad72a00b7f5e64d062f37176f4c18a433e3ebe405686f7ab13aa7a49085a757` |

```powershell
Get-FileHash .toolchain/blood.zip, .toolchain/atomic.tar.zst
tar.exe -xmf .toolchain/blood.zip -C .toolchain
tar.exe -xmf .toolchain/atomic.tar.zst -C .toolchain
Copy-Item .toolchain/ucrt64/lib/libatomic.a .toolchain/atomic.lib
$env:Path = "$pwd\.toolchain\bin;$env:Path"
$env:LIB = "$pwd\.toolchain;$env:LIB"
$env:BLOOD_CC = (Get-Command clang.exe).Source
$env:BLOOD_OFFLINE = '1'
$env:BLOOD_CPU = 'x86-64'
$out = "$env:LOCALAPPDATA\Bloodsynth\Dev\windows-023"
$env:BLOOD_CACHE_DIR = $out
New-Item -ItemType Directory -Force $out, target
blood --version
blood run --release tools/pack12.blood -- prepare
blood run tools/clap_coff.blood
llvm-lib /out:.toolchain/clapdata.lib target/clap-entry.obj
blood check
blood lint
```

Use compiler `#5451f8f8` and store `#ce5d0f30`. The CLAP entry object is data with linker relocations. All callbacks are compiled from Blood. Stop on errors and inspect lint advisories.

## Build and check

```powershell
blood build bloodsynth.main --release -o "$out\Bloodsynth.exe"
Copy-Item "$out\Bloodsynth.exe" target
blood build vst --release --lto off --emit cdylib -o "$out\vst.dll"
Copy-Item "$out\vst.dll" target
blood build vst.main --release -o "$out\vstbundle.exe"
& "$out\vstbundle.exe"
blood build clap --release --lto off --emit cdylib -o "$out\Bloodsynth.clap"
Copy-Item "$out\Bloodsynth.clap" target
blood test bloodsynth --engine native --release -k Platform
blood test --engine native --release -k "bundle."
blood test vst --engine native --release --timeout 500
blood test clap --engine native --release --timeout 500
.\target\Bloodsynth.exe --smoke
.\target\Bloodsynth.exe --director-check
.\target\Bloodsynth.exe proof
& "$out\vstbundle.exe" --editor-check
& "$out\vstbundle.exe" --rack-check 1 1708
& "$out\vstbundle.exe" --finish-check
blood build audit.main --release -o "$out\audit.exe"
& "$out\audit.exe"
```

The optional `--output-check` opens the default playback device, submits silence until each buffer has been reused, then closes it. The smoke test injects MIDI into private scratch buffers and checks recovery from queue saturation. The Rack check prints slot, key and zone count after rendering all prepared zones. The finish check plays Rhodes Mk I with FX off and every available finish. Both reject non-finite and silent output. Use [pluginval](https://github.com/Tracktion/pluginval/releases) at strictness 10 and [clap-validator](https://github.com/free-audio/clap-validator/releases) on the packaged modules. Host scanners must start a fresh process to load a changed file. Windows modules stay mapped until process exit to keep the Blood runtime's thread cleanup callback valid.

## Package

Install WiX 5.0.2 with the .NET SDK. Run the UI extension command in the repository root. The Blood tool authors a per-user MSI with no scripted custom actions. Preview 1 has installer version 0.23.46. Keep the upgrade code stable and increment the installer version for each public rebuild.

```powershell
dotnet tool install wix --version 5.0.2 --tool-path "$out\wix"
& "$out\wix\wix.exe" extension add WixToolset.UI.wixext/5.0.2
# Use a licensed x64 Visual Studio redistribution directory.
$crt = Join-Path $env:VCToolsRedistDir 'x64/Microsoft.VC145.CRT/vcruntime140.dll'
if ((Get-AuthenticodeSignature $crt).Status -ne 'Valid') { throw 'Invalid Microsoft runtime' }
Copy-Item $crt target/
editbin.exe /NOLOGO /SUBSYSTEM:WINDOWS target/Bloodsynth.exe
if ($LASTEXITCODE) { throw 'Studio subsystem update failed' }
blood run tools/windows_installer.blood -- "$out\wix\wix.exe"
blood run tools/windows_archives.blood
Get-FileHash target/Bloodsynth-Windows-x64*.zip, target/Bloodsynth-Windows-x64.msi
```

Test administrative extraction into an empty folder with `msiexec.exe /a`. Compare hashes against the build and check all component choices in a clean user profile. Before a stable release, test upgrades and removal with user projects present, cross-machine project and patch exchange, DAW recall, physical MIDI, changes of output and monitor scaling. See [the user guide](Windows.md) for current limitations.
