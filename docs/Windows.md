# Bloodsynth on Windows

Windows 10/11 x64 developer preview, Core 0.23.0. This unsigned build runs offline and contains no private recording banks.

[Get the Windows installer](https://github.com/LordEmonad/bloodsynth/releases/tag/windows-0.23.0-preview.2) · [Build from source](https://github.com/LordEmonad/bloodsynth/blob/windows-0.23.0-preview.2/docs/Windows-build.md)

## Install

Quit Bloodsynth and your DAW. Open **Bloodsynth-Windows-x64.msi** and keep the default choices for Studio, VST3 and CLAP. Choose **Install** and open **Bloodsynth Studio** from Start. Studio includes its own Microsoft runtime. It starts muted. Turn on sound in Studio when ready.

For a plug-in-only installation, turn off the features you don't want. Reopen your DAW and rescan plug-ins. If the host reports a missing VCRUNTIME140.dll, use the [Microsoft x64 Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe).

For updates, close Studio and your DAW and run the newer installer over the existing version. Keep a backup of your projects. The preview is unsigned. Check the download source before approving it and respect Windows or organization blocks.

| Component | Location |
| --- | --- |
| Studio | `%LOCALAPPDATA%\Programs\Bloodsynth\Bloodsynth.exe` |
| VST3 | `%LOCALAPPDATA%\Programs\Common\VST3\Bloodsynth.vst3` |
| CLAP | `%LOCALAPPDATA%\Programs\Common\CLAP\Bloodsynth.clap` |
| Notices | `%LOCALAPPDATA%\Programs\Bloodsynth\Notices` |

You can also unzip the portable build and run the executable directly. For manual installation copy the complete VST3 folder or the CLAP file into the corresponding plug-in directory. Keep the notices. Avoid installing a second copy in another scan path.

Open **Bloodsynth Studio** from Start. Search for Rhodes, select Rhodes Mk I and click a key or use A W S E D F T G Y H U J K. Z and X change the octave. Use Panic to clear held notes. Select your own MIDI input to start receiving notes. **Refresh devices** returns to default playback with MIDI off.

Use **New take** to render an offline brief. Select a layer, adjust timing or gain, then play the mix or solo the selected layer. **Revise** applies the next instruction to the current scene. **Export WAV** writes the last rendered preview. **Save as** writes a new .bloodstudio file. Use **Save patch** for a .vstpreset with the current instrument controls. Choose a fresh name for each export. Plug-ins use host audio and MIDI.

The **Timeline** menu adds redo, duplicate, delete, frame nudges at 24 fps, pan, duration, tone, room and fades. The **Rack sequence** menu edits the project’s 16 steps, pitch, tempo, length and articulation. Select a Rack sound first. Cycle through silent, soft and full steps and then choose **Play pattern**. The **File** menu exports MIDI and cue sheets. **Forge** adjusts the eight macros and duration. Imported scores remain separate from the scratch Rack pattern.

Use Installed apps to modify or remove Bloodsynth Core. Installer-owned files are separate from projects and user recordings. Keep projects outside the installation directories. A DAW restart is required to replace loaded modules.

## Preview limits

Connected Director providers are unavailable on Windows. The Windows desktop provides a subset of the Mac editing tools. Picture playback depends on installed Windows MCI codecs. Use the command line for additional offline tools. No Windows Audio Unit, Intel Mac or ARM64 Windows binaries are included.
