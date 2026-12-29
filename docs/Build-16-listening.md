# Listening and host checks · Mac build 16

These observations supplement the [build checks](Build-16.md). The private examples folder has the stereo mixes, source projects and three pairs in `Compare`. Keep the answer keys separate until after listening. The A and B files use randomized order and match RMS within 0.001 dB in each pair. RMS matching reduces level bias. It does not ensure identical perceived loudness.

| Pair | What changed | What to listen for |
| --- | --- | --- |
| Hard Rain | Previous release example and build 16, 10 seconds each | Compare individual drops and the bed behind the first thunder crack. |
| Cathedral | Previous release example and a Director revision in build 16, 18 seconds each | Listen to the strike around 13 seconds and the metallic decay above the rumble. |
| Lighthouse | Two signed-in ChatGPT proposals rendered with the same final engine, 14 seconds each | The second request softened lightning and changed the texture of rain against glass. The bolt stays at 8 seconds. |

The listening pass used mono monitoring excerpts. Cathedral had the most audible change, with a clearer bell over the thunder and a lingering horn-like tone. The difference between rain beds was subtler. The wind in Lighthouse stayed prominent. These are informal observations. No independent listening votes were collected. The pairs compare revisions within Bloodsynth and cannot establish preference over another product.

The three revised stereo files were analyzed separately at 48 kHz. Hard Rain measured −18.00 LUFS and −2.41 dBTP. Cathedral and Lighthouse each measured −18.01 LUFS and −1.60 dBTP. All three passed strict analysis with zero detected clicks or clipped samples.

## GarageBand 10.4.8 and the installed Audio Unit

The test used an isolated project, one MIDI note and the existing 0.2.0 build 15 Audio Unit. The first 44.1 kHz stereo WAV and the AAC export after reopening both decoded with signal. GarageBand retained the instrument assignment. The host UI timed out after export, so closing the test session could not be confirmed.

The original WAV failed the standard delivery checks for loudness, peak headroom and DC offset. It had no detected clicks or clipped samples. A separate run through the installed build 16 Mix tool converted the source to 48 kHz and applied a −18 LUFS target and −1.5 dBTP ceiling. Both files remain available for inspection.

| Measurement | GarageBand WAV | Bloodsynth Mix float print |
| --- | ---: | ---: |
| Integrated LUFS | −6.33 | −18.00 |
| True peak dBTP | −0.06 | −11.77 |
| Largest absolute channel DC | 0.01144 | 0.00297 |
| Clicks / clipped samples | 0 / 0 | 0 / 0 |
| Strict analysis | Failed | Passed |

The gain reduction also reduced the absolute DC offset. The source of the original offset remains unisolated. This check covers one offline note, recall and finishing. It does not establish live performance, unattended host stability or compatibility with other DAWs.
