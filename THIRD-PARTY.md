# Third-party software in Airplayn

Airplayn runs these as separate programs, in `Airplayn.app/Contents/Helpers`. They are unmodified.

| Program | Version | License | Source code |
|---|---|---|---|
| ffmpeg, ffprobe (Jellyfin's portable build) | 8.1.3-2 | GPL version 3 | https://github.com/jellyfin/jellyfin-ffmpeg/tree/v8.1.3-2 |
| Node.js (`airplayn-engine`) | 26.15.1 | MIT, with other licenses for its parts | https://github.com/nodejs/node/tree/v26.15.1 |

- ffmpeg's license: `licenses/ffmpeg-GPL-3.0.txt`. ffmpeg is a trademark of Fabrice Bellard. Its complete source, including the build scripts for the libraries inside it, is at the address above.
- Node.js's license: `licenses/node-LICENSE.txt`

Airplayn isn't affiliated with Apple, AIOStreams, FFmpeg, Jellyfin, Node.js, Proton, Stremio or TorBox. AirPlay, Apple TV and FaceTime are trademarks of Apple Inc.
