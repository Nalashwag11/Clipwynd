# What Clipwynd is made of

Clipwynd includes work by other people. This page lists it, with the licence of each part and where its source code is. Checked on 30 December 2026 against the files in the app folder. This is a careful summary, not legal advice.

**Not affiliated.** Clipwynd is an independent project. It is not made, approved or sponsored by any game company, by the OBS Project, by the FFmpeg project or by Microsoft. Game names are only used to say which game a recording is from. All names belong to their owners.

**Riot Games notice.** Clipwynd isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

## The licence in short

- Clipwynd's own code is GPL-2.0-or-later. The text is in `LICENSE`, the code is in the `source` folder.
- The FFmpeg files that come with OBS are built as "GPL version 3 or later", and they run inside Clipwynd. **So the app as a whole is passed on under GPL version 3.** The text is in `licenses\FFmpeg-GPLv3.txt`.
- You may use, copy, change, share and even sell it. If you pass it on, pass on the source code (or clear directions to it) and these licences too, and do not add limits of your own.
- There is no warranty.

## Main parts

| Part | Version | Licence | Used for | Source and licence text |
| --- | --- | --- | --- | --- |
| Clipwynd | see Settings > Hotkeys and app | GPL-2.0-or-later | The app | `source` folder, `LICENSE` |
| OBS Studio engine and modules (`obs.dll`, `libobs-*.dll`, `w32-pthreads.dll`, `obs-*.exe`, `core\`, `data\libobs`), unmodified | 33.0.3 | GPL-2.0-or-later | Recording and streaming | [OBS-Studio-33.0.3-Sources.tar.gz](https://github.com/obsproject/obs-studio/releases/tag/33.0.3), `licenses\OBS-GPLv2.txt` |
| FFmpeg libraries from OBS (`avcodec`, `avdevice`, `avfilter`, `avformat`, `avutil`, `swresample`, `swscale`) | 8.1.2 | GPL-3.0-or-later as built | Sound encoding, writing files | [FFmpeg, commit 38b88335](https://github.com/FFmpeg/FFmpeg/tree/38b88335f99e76ed89ff3c93f877fdefce736c13), build scripts in [obs-deps 2026-10-23](https://github.com/obsproject/obs-deps/tree/2026-10-23), `licenses\FFmpeg-GPLv3.txt` |
| FFmpeg program (`ffmpeg.exe`, gyan.dev "essentials" build), unmodified, started as a separate program | 9.1 | GPL-3.0 | Trimming, thumbnails, smaller files | [FFmpeg, commit 74e4393595](https://github.com/FFmpeg/FFmpeg/commit/74e4393595), [the build](https://github.com/GyanD/codexffmpeg/releases/tag/9.1), [its libraries](https://www.gyan.dev/ffmpeg/builds/#libraries), `licenses\FFmpeg-GPLv3.txt` |
| .NET runtime and Windows Desktop runtime (`runtime\`) | 10.0.16 | MIT. A few files, including `coreclr.dll`, use the Microsoft .NET Library licence. `D3DCompiler_47_cor3.dll` uses the Windows SDK licence | Runs the app | [Which file has which licence](https://github.com/dotnet/core/blob/main/license-information-windows.md), [source](https://github.com/dotnet/runtime) |
| WebView2 SDK (`Microsoft.Web.WebView2.*.dll`, `WebView2Loader.dll`) | 1.0.4402.50 | BSD 3-clause | Shows the window's contents | [NuGet package](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4402.50) (`LICENSE.txt`, `NOTICE.txt`). The WebView2 Runtime itself is part of Windows and is not included |
| Microsoft C++ runtime installer, unmodified (`vcrt\vc_redist.x64.exe`) | 14.52 | Microsoft Visual Studio licence, not open source | Needed by OBS on PCs that lack it | [Microsoft's rules for passing it on](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files) |

## Smaller libraries that came with OBS

The licence texts are in `licenses\libraries\obs`. Exact versions and source addresses are in the [obs-deps 2026-10-23 build scripts](https://github.com/obsproject/obs-deps/tree/2026-10-23).

| Library | Version | Licence | Where it is |
| --- | --- | --- | --- |
| x264 | r3106 | GPL-2.0-or-later | `libx264-164.dll` |
| libcurl | 8.12.1 | curl licence (MIT style) | `libcurl.dll` |
| zlib | 1.3.1 | zlib | `zlib.dll` |
| SRT | 1.5.2 | MPL-2.0 | `srt.dll` |
| librist | 0.2.7 | BSD 2-clause | `librist.dll` |
| libdatachannel (with libjuice, usrsctp, libsrtp, plog) | 0.24.2 | MPL-2.0 (libjuice MPL-2.0, usrsctp and libsrtp BSD, plog MIT) | `datachannel.dll` |
| Mbed TLS | 3.6.4 | Apache-2.0 or GPL-2.0-or-later | inside `datachannel.dll` and others |
| libpng | 1.6.47 | libpng licence | built for the libraries above |
| librtmp, libcaption, libnsgif, BLAKE2, w32-pthreads, media-playback (parts of OBS Studio) | with OBS 33.0.3 | LGPL-2.1-or-later, MIT, MIT, CC0 or Apache-2.0, LGPL-2.1, ISC | inside the OBS files |
| Opus, Ogg, Vorbis, Theora | 1.5.2, 1.3.5, 1.3.7, 1.1.1 | BSD 3-clause | inside `avcodec` |
| libvpx | 1.14.1 | BSD 3-clause | inside `avcodec` |
| libaom, SVT-AV1 | 3.13.1, 2.3.0 | BSD, with the AOMedia patent licence | inside `avcodec` |
| LAME | 3.100 | LGPL-2.0-or-later | inside `avcodec` |
| Jansson | 2.14.1 | MIT | inside `obs.dll` |
| Intel VPL, AMD AMF, NVIDIA codec headers | 2.14.0, 1.5.0, see scripts | MIT | the graphics card encoders. The drivers themselves are not included |

`ffmpeg.exe` has more libraries built in, among them x264, x265, libass, GnuTLS, LAME, Opus, libvpx, libaom, SRT and libssh. The full list is on the page linked above, and the licence texts are in `licenses\libraries\ffmpeg` and `licenses\libraries\obs`.

## Not from others

- The icon, sounds, themes and page design are Clipwynd's own. The sounds are worked out in code. So are the songs for the trim editor (`design\make-music.js`): they are original, contain no recordings of others, and may be used freely in your own videos.
- Fonts are the ones already in Windows. None are included.
- Game icons are read from games on your own PC when the app runs. None are included.

## Video formats

H.264, HEVC and AAC are covered by patents in some countries. The GPL gives no rights to patents of other companies. AV1 was designed to be free of fees, though some companies dispute that.
