# AI Quantum Studio · OBS scenes

**v1.0.0** · Five scenes for presenting on camera, teaching from a desktop and walking through a terminal. One shared filter removes the camera background in all three presenter views.

| Choose one collection | Capture sources | Verification |
| --- | --- | --- |
| [Studio-macOS.json](Studio-macOS.json) | macOS Screen Capture, AVFoundation camera and Core Audio | Based on a working Mac layout. The portable copy passed a libobs parsing and layer check. |
| [Studio-Omarchy.json](Studio-Omarchy.json) | Wayland screen capture via PipeWire, V4L2 camera and PulseAudio input via PipeWire | Passed the same file checks. Hardware and live rendering still need testing on Omarchy. |

**Start offline.** The microphone starts muted. The three display layers start hidden. The camera can become active on import. A missing or disabled background filter can expose the room. Check the preview before recording, streaming or starting a virtual camera.

## Restore on a new computer

1. Download the repository with **Code → Download ZIP** and extract it. Choose the JSON for your operating system. Keep the original download for rollback.
2. Verify and install OBS Studio and Background Removal using the links and checks below. Restart OBS after installing the plugin. On Omarchy, check the CPU architecture, graphics support and package compatibility, especially on Apple Silicon. Use the plugin packaged for the same installation method as OBS. The upstream guide lists Arch and Flatpak options.
3. Create a clean **Profile → New** and set video and audio using the table below. Choose **Scene Collection → Import → Browse**, select the JSON and click **Import**. Then open **Scene Collection** again and select **AI Quantum Studio - macOS Recovery** or **AI Quantum Studio - Omarchy Recovery**.
4. Select **05 Camera Cutout**. In Sources, double-click **SONY ZV-E10** and select the capture device. The reference setup uses the Sony HDMI output into a Cam Link 4K, with a 3840 × 2160 input at about 30 fps. Use 1920 × 1080 at 30 fps if the device or USB link needs it. On Linux, select the appropriate V4L2 device.
5. In the **Scenes** list, right-click **05 Camera Cutout → Filters**. Check that **Background Removal** is enabled and the room disappears. If missing, install the plugin and reimport the clean JSON. Keep the filter on this scene only. Check **01 Host** at full size before continuing.
6. In **04 Screen Only**, open the screen source properties. Choose the presentation display locally. The Linux desktop may show a sharing picker earlier. With streaming and recording stopped, display a harmless test page, show the source with the eye icon and inspect all four edges. On macOS the shared Crop/Pad filter removes 56 input pixels from the top. Adjust it for the display scale. On Omarchy add a crop for the actual panel height if needed. The menu crop cannot hide notifications, other windows or private tabs.
7. Enable the display eye separately in **02 Demo** and **03 Terminal**. Their camera placements are already locked. Switch among the scenes and verify that labels, tabs and terminal text remain readable.
8. In **Settings → Audio**, select the capture card audio once under **Mic/Aux** or choose another microphone. Leave unused inputs disabled. Keep capture-source audio muted to avoid doubling. Check the mixer before unmuting Mic/Aux. Record a short local test and listen back for echo and lip sync. Connect a broadcast service locally only after that test.

## Scene map

Coordinates use a 1920 × 1080 canvas. The origin is the upper-left corner.

| Scene | Contents | Position and size |
| --- | --- | --- |
| 01 Host | 05 Camera Cutout alone | Full canvas. Empty space appears black in OBS. |
| 02 Demo | Display and 05 Camera Cutout | Lower right at (1376, 792), 512 × 288 |
| 03 Terminal | Display and 05 Camera Cutout | Upper right at (1504, 32), 384 × 216 |
| 04 Screen Only | Display alone | Full canvas, initially hidden |
| 05 Camera Cutout | One shared camera and one Background Removal filter | Full canvas |

To change the background in Host, add a visual layer **below** the locked cutout. Leave the raw camera inside 05. Adjusting the mask in 05 updates Host, Demo and Terminal together.

## Filter and profile reference

The saved mask uses pipeline 0, mask refinement on, Guided refinement (method 1), threshold **0.50** and load budget **0.75**. Blur and replacement are off. Start with a plain light backdrop and neutral white lighting. If a dark backdrop cuts into dark hair or clothing, try **0.40**. A lower threshold may let the chair or room show through. Check the result while moving. No chroma key is required.

OBS stores [scene collections](https://obsproject.com/kb/scene-collections) and profile settings separately. Recreate the following in the profile.

| Control | Portable starting point |
| --- | --- |
| Settings → Video | Base 1920 × 1080, output 1920 × 1080, 30 fps. Bicubic if scaling. |
| Settings → Advanced → Video | SDR, NV12, Rec. 709, Partial (limited) range |
| Settings → Audio | 48 kHz, stereo |
| Audio Mixer | Mic/Aux at 0.0 dB, centered, 0 ms sync offset, monitoring off. Unmute only after selecting the input. |
| Settings → Output | Reference stream encoder x264, 6000 kb/s video and 160 kb/s audio. Adapt to the destination and connection. The Mac recording encoder was Apple HEVC. Choose a locally supported encoder on Linux. |
| Scene transition | Cut |

The original Mac profile scaled the 1080p canvas to 5120 × 2880. The portable recommendation keeps output at 1080p to avoid that upscale. Neither JSON changes an existing profile.

## Credits and software verification

- **[OBS Studio 33.0.3](https://github.com/obsproject/obs-studio/releases/tag/33.0.3)** by the OBS Project and contributors. [GNU GPL v2 or later](https://github.com/obsproject/obs-studio/blob/33.0.3/COPYING) · [Project](https://obsproject.com/).
- **[Background Removal 2.1.0](https://github.com/royshil/obs-backgroundremoval/releases/tag/2.1.0)** by [Roy Shilkrot](https://github.com/royshil) (© 2021–2026) and [Kaito Udagawa](https://github.com/umireon) (© 2023–2026). [GNU GPL v3 or later](https://github.com/royshil/obs-backgroundremoval/blob/2.1.0/LICENSE) · [Installation and license details](https://github.com/royshil/obs-backgroundremoval/blob/2.1.0/README.md).
- The plugin’s [NOTICE](https://github.com/royshil/obs-backgroundremoval/blob/2.1.0/NOTICE) credits the MediaPipe SelfieSegmenter landscape model, © 2021 Google LLC, under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). The macOS crop uses OBS’s built-in Crop/Pad filter.

This repository distributes configuration and documentation only. Upstream licenses apply to their respective software and model. Download software directly from its maintainers.

### Mac release checks

These SHA-256 checksums refer only to the listed files. Both matched their published GitHub release digests. Existing public VirusTotal reports showed the following results when checked on 2026-12-29.

| Release artifact | SHA-256 | Detections |
| --- | --- | --- |
| OBS-Studio-33.0.3-macOS-Apple.dmg | `92212873b6f84c54285203cac3f846590ac00dfad76b312cf266100ff5edf0c8` | [0/61](https://www.virustotal.com/gui/file/92212873b6f84c54285203cac3f846590ac00dfad76b312cf266100ff5edf0c8/detection) |
| obs-backgroundremoval-2.1.0-macos.pkg | `41c8f92a86d9ce3aaa97ed3a94e55d4d79c95f92e16551242c8fb87878881f79` | [0/62](https://www.virustotal.com/gui/file/41c8f92a86d9ce3aaa97ed3a94e55d4d79c95f92e16551242c8fb87878881f79/detection) |

For each install or update, check the publisher and release tag, compare the download’s SHA-256 with the exact upstream asset and verify the platform signature. On macOS use `shasum -a 256` with the downloaded file and check the installer certificate. The reference plugin installer was signed by Roy Shilkrot. On Linux verify package signatures and review any community build recipe and sources. Use a current local malware scanner and look up the public package digest. Never submit personal configuration for scanning. Stop on a mismatch, untrusted publisher or unexplained warning. A matching digest and zero detections cannot guarantee safety.

## Update and roll back

1. Work in a duplicate collection. Keep the live OBS directory and raw exports outside this repository. Copy only reviewed layout coordinates, non-sensitive audio values and filter settings into the templates. Leave the generic source identifiers and local device selectors as supplied.
2. Check both files for unexpected sources, paths, URLs, account data, credentials, device identifiers, display identifiers, portal grants or scripts. Keep display layers hidden and inputs muted. Inspect the entire Git diff before committing. The ignore file limits new files, but cannot protect changes inside tracked files.
3. Test import offline, record the software versions and checks, and commit the reviewed files together with a version number. For rollback open the earlier commit in GitHub, choose **Browse files → Code → Download ZIP**, and import into a separate collection. Device choices stay on the machine.
