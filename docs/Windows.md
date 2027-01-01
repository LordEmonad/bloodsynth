# Bloodsynth on Windows

Windows 10/11 x64 developer preview, Core 0.23.0. This unsigned build runs offline and contains no private recording banks.

## Install

Close your DAW and Bloodsynth before installing or upgrading. Open **Bloodsynth-Windows-x64.msi**. In the feature tree choose which items to install. For a VST3-only installation, set Studio and CLAP to unavailable. Reopen your DAW and rescan plug-ins.

| Component | Location |
| --- | --- |
| Studio | `%LOCALAPPDATA%\Programs\Bloodsynth\Bloodsynth.exe` |
| VST3 | `%LOCALAPPDATA%\Programs\Common\VST3\Bloodsynth.vst3` |
| CLAP | `%LOCALAPPDATA%\Programs\Common\CLAP\Bloodsynth.clap` |
| Notices | `%LOCALAPPDATA%\Programs\Bloodsynth\Notices` |

You can also unzip the portable build and run the executable directly. For manual installation copy the complete VST3 folder or the CLAP file into the corresponding plug-in directory. Keep the notices. Avoid installing a second copy in another scan path.

Open **Bloodsynth Studio** from Start. Search for Rhodes, select Rhodes Mk I and click a key or use A W S E D F T G Y H U J K. Z and X change the octave. Use Panic to clear held notes. Select your own MIDI input to start receiving notes. **Refresh devices** returns to default playback with MIDI off.

Use **New take** to render an offline brief. Select a layer, adjust timing or gain, then play the mix or solo the selected layer. **Revise** applies the next instruction to the current scene. **Export WAV** writes the last rendered preview. **Save as** writes a new .bloodstudio file. Use **Save patch** for a .vstpreset with the current instrument controls. Choose a fresh name for each export. Plug-ins use host audio and MIDI.

Use Installed apps to modify or remove Bloodsynth Core. Installer-owned files are separate from projects and user recordings. Keep projects outside the installation directories. A DAW restart is required to replace loaded modules.

## Preview limits

Connected Director providers are unavailable on Windows. The Windows desktop provides a subset of the Mac editing tools. Picture playback depends on installed Windows MCI codecs. Use the command line for additional offline tools. No Windows Audio Unit, Intel Mac or ARM64 Windows binaries are included.
