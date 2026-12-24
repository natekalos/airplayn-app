<p align="center"><img src="images/banner.png" alt="Airplayn, your media center for Mac and Apple TV" width="100%"></p>

<h2 align="center"><a href="https://github.com/natekalos/airplayn-app/releases/latest">Download Airplayn for Mac</a></h2>
<p align="center">Free, for Apple silicon and Intel Macs with macOS 13.5 or later</p>

Airplayn is a media center for your Mac. Browse movies and shows, keep track of what you're watching, and play it all on your Mac or on your TV through an Apple TV, with 4K, HDR, surround sound and subtitles.

<p align="center"><img src="images/home.png" alt="Airplayn's home screen, with a featured show, Continue Watching and Top Picks for You" width="100%"></p>
<p align="center"><sub>Shown with sample titles and artwork.</sub></p>

| | |
|---|---|
| **Browse** | Movies, shows and what's in theaters, by category, decade or rating |
| **Search** | Ask the way you'd say it, like "funny movies from the 80s" |
| **Your library** | Continue Watching, My List, Loved and History, kept on your Mac |
| **Recommendations** | Picked from what you watch and love, worked out on your Mac |
| **Play on your TV** | AirPlay to an Apple TV, including MKV files that Apple's own player can't open |
| **Watch together** | Send a friend a room code and they watch along with you. They only need Airplayn |

Airplayn doesn't include or host any video. It plays your own files, links you open, and streams from an [AIOStreams](https://github.com/Viren070/AIOStreams) setup you connect yourself. Only watch what you have the right to.

## Install

1. [Download Airplayn](https://github.com/natekalos/airplayn-app/releases/latest) (the file ending in `.dmg`) and open it.
2. Drag Airplayn into Applications, then open it.
3. The first time, macOS says it can't verify Airplayn, because it isn't signed with a paid Apple Developer account. Click **Done**, go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.

You do step 3 once for each version. If macOS asks to find devices on your local network, allow it, or your Apple TV won't show up.

<p align="center"><img src="images/welcome.png" alt="The welcome screen, asking whether to use the internet only through a VPN" width="760"></p>

## Watch together

Start a room, send your friend the code, and stay on your call. The movie goes from your Mac to theirs, encrypted, and play, pause and skip stay matched.

A friend on your Wi-Fi can join right away. For friends elsewhere, use a VPN with port forwarding turned on (in Proton VPN, connect to a P2P server). The app tells you whether friends can connect and how much upload speed the movie needs. People in the room see your first name, and your Mac sees a guest's IP address.

## Privacy

- No accounts, ads or analytics. Your history stays on your Mac.
- By default, Airplayn only uses the internet through a VPN and stops if it drops. You can choose your normal connection when you first open it, or later in Settings.
- Your AIOStreams link is kept in your Mac's Keychain and never given to anyone in a room.
- Titles and artwork come from Stremio's public catalog, and the in-theaters list comes from Wikipedia. Room messages pass through two public relays that can't read them.

[Third-party software and licenses](THIRD-PARTY.md)
