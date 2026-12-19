<p align="center"><img src="screenshots/mac-hero.png" width="860" alt="Hush on a Mac, playing one song on four speakers"></p>

# Hush

**One sound, on every speaker.** Hush plays your computer on the speakers you tick: headphones, Bluetooth, and the Wi-Fi speakers around the house, all at once and in time. It also pauses the music when a call starts.

For **Mac, Windows and Linux**. Website: **[hush-audio.vercel.app](https://hush-audio.vercel.app)**

## How it works, in half a minute

<p align="center"><img src="screenshots/how-it-works.gif" width="860" alt="An animation: a computer normally plays on one speaker. With Hush you tick rooms and they all join in, from any app, with a Talk button, auto-pause for calls and a Bedtime set with a sleep timer."></p>

1. **Normally, one speaker at a time.** A computer plays in one place: its own speaker, or your headphones.
2. **Tick the rooms, they all join in.** Headphones, Bluetooth and the Wi-Fi speakers around the house play together, in time.
3. **Any app, not only music.** A browser tab, a podcast or everything on the computer, each app at its own volume.
4. **Talk to the whole house.** Press Talk and your voice comes out of the rooms you choose.
5. **A call starts, the music pauses itself.** It carries on when the call ends.
6. **Bedtime in one click.** Save rooms as a set, with a sleep timer.

The same film plays on the [website](https://hush-audio.vercel.app/#how), where you can step through it.

## Download

| | Download | Needs |
|---|---|---|
| **Mac** | [Hush-Mac.dmg](https://github.com/aaroneliason/hush/releases/latest/download/Hush-Mac.dmg) | macOS 26, Apple silicon |
| **Windows** | [Hush-Windows-Setup.exe](https://github.com/aaroneliason/hush/releases/latest/download/Hush-Windows-Setup.exe) | Windows 10 (2004 or newer) or 11, 64-bit |
| **Ubuntu, Debian, Mint** | [Hush-Linux.deb](https://github.com/aaroneliason/hush/releases/latest/download/Hush-Linux.deb) | Ubuntu 22.04+, Debian 12+, Mint 21+, 64-bit |
| **Any other Linux** | [Hush-Linux.AppImage](https://github.com/aaroneliason/hush/releases/latest/download/Hush-Linux.AppImage) | 64-bit, PulseAudio or PipeWire |

Free to download. No account. Every new install gets **3 free days of Pro**, no card.

## Why people use it

- **Every room at once.** Tick the kitchen, the living room and your headphones. The same song plays on all of them, lined up so there is no echo between rooms.
- **Google speakers included.** Nest and Google Home speakers, speaker groups and Chromecast TVs show up by themselves.
- **Any app, not just music.** Send a podcast, a browser tab or a game to the speakers, each at its own volume.
- **A volume for every speaker.** One slider per room, in one place.
- **It pauses for calls.** When a microphone turns on, the music stops. When the call ends, it comes back.
- **Broadcast.** Talk to the house through the speakers you pick: "Dinner's ready."
- **Speaker sets and a sleep timer.** "Whole house", "Dinner", "Bedtime", one press each.
- **Private.** No account, no tracking, no ads. Sound goes from your computer to your own speakers and nowhere else.

<p align="center">
<img src="screenshots/mac-apps.png" width="410" alt="A volume for every app">
<img src="screenshots/mac-broadcast.png" width="410" alt="Broadcast to the speakers you choose">
</p>
<p align="center">
<img src="screenshots/mac-sets.png" width="410" alt="Speaker sets and the sleep timer">
<img src="screenshots/mac-pause.png" width="410" alt="Auto-pause for calls">
</p>

**On Windows and Linux** it looks the same:

<p align="center">
<img src="screenshots/windows.png" width="410" alt="Hush on Windows">
<img src="screenshots/linux.png" width="410" alt="Hush on Linux">
</p>

## Set it up

### Mac
1. Open `Hush-Mac.dmg` and drag Hush into Applications.
2. Open Hush. It is signed and checked by Apple, so it opens without a warning.
3. Say yes when macOS asks about sound and your local network. That is how Hush reaches your speakers.
4. Press play in Apple Music or Spotify, then tick the speakers you want.

### Windows
1. Open `Hush-Windows-Setup.exe`. No administrator password is needed.
2. **Windows will warn you. That is expected.** Windows warns about every new app until many people have installed it, and Hush is new. Nothing is wrong with the file.
   - **In your browser:** if it says the file "isn't commonly downloaded", choose **Keep**. In Edge: the three dots next to the file, **Keep**, then **Show more** and **Keep anyway**.
   - **When you open it:** a blue box says **"Windows protected your PC"**. Choose **More info**, then **Run anyway**. You only do this once.
   - To be sure you have the real file, compare it with [`SHA256SUMS.txt`](https://github.com/aaroneliason/hush/releases/latest/download/SHA256SUMS.txt). The [website](https://hush-audio.vercel.app/#windows-warning) has pictures of both steps.
3. Hush opens and sits by the clock. Play something, then tick your speakers.

### Linux
- **Ubuntu, Debian, Mint:** open `Hush-Linux.deb`, or run `sudo apt install ./Hush-Linux.deb`.
- **Anything else:** `chmod +x Hush-Linux.AppImage`, then open it.
- On GNOME, install the **AppIndicator** extension to see Hush by the clock.

Want to be sure a download is whole? Compare it with `SHA256SUMS.txt` on the [release page](https://github.com/aaroneliason/hush/releases/latest).

## Mac, Windows and Linux: what to expect

| | Mac | Windows | Linux |
|---|---|---|---|
| Several speakers at once, in time | Yes | Yes | Yes |
| Google Cast speakers, groups and TVs | Yes | Yes | Yes |
| AirPlay speakers | No | No | No |
| Pick which apps you hear, each at its own volume | Yes | Yes. An app shows up once it has made a sound. | Yes. An app shows up once it has made a sound. |
| Song, cover, play and skip | Apple Music and Spotify | Any player Windows shows in its own media controls (Spotify, Apple Music, browsers) | Players that support MPRIS (Spotify, most players and browsers) |
| Volume keys for any speaker | Yes | No. The keys keep working the computer's own speaker. | No. The keys keep working the computer's own speaker. |
| Auto-pause when a call starts | Yes | Yes | Yes |
| Broadcast, speaker sets, sleep timer, colors | Yes | Yes | Yes |
| Where it lives | Menu bar | By the clock | By the clock (GNOME needs the AppIndicator extension) |
| Bluetooth speakers kept in time | Lined up automatically | Estimated, so they can be slightly off | Yes |
| Opens without a warning | Yes, checked by Apple | No. Windows shows a blue box once. | Yes |

Good to know on every system:

- Google speakers run about 0.4 seconds behind. Hush holds the other speakers back to match, so music is in time, but video can look a little ahead of its sound.
- On Windows, while Hush carries an app's sound, that app is turned almost all the way down in the Windows mixer so you don't hear it twice. Hush puts it back when it stops.
- Calls stay on your headset. Hush doesn't send them around the house.

## Apple Music or Spotify

Both work on every system. The difference is how you start.

| | Apple Music | Spotify |
|---|---|---|
| **Mac** | The source Hush starts with. Press play and tick speakers. Song, cover, play and skip are there right away. | Add Spotify under **Sound from**. macOS asks once whether Hush may control Spotify. Say yes to get the song, play and skip. |
| **Windows** | Use the Apple Music app from the Microsoft Store. Play a song once, then tick Apple Music under **Sound from**. | Play a song once, then tick Spotify under **Sound from**. |
| **Linux** | There is no Apple Music app. Play it in a browser and pick the browser. | Play a song once, then tick Spotify under **Sound from**. |

Hush carries the sound of your computer, so it works with a free Spotify account and needs no Spotify Connect. Music playing in the Spotify or Apple Music app on your phone is not part of it.

## Free and Pro

| Free, for good | Pro |
|---|---|
| Auto-pause for calls | Several speakers at once |
| A volume slider for every speaker | Wi-Fi (Google) speakers |
| Play, pause and skip | Any app as the source, app volumes |
| | Broadcast, speaker sets, sleep timer, colors |

**Pro is $2.99 a month, or $19.99 once for Lifetime.** You buy from inside Hush. It opens our shop in your browser, and a licence key arrives by email. Paste the key into Hush and Pro is on.

## Questions about keys

**How many computers does one key cover?** Three, in any mix of Mac, Windows and Linux.

**I pay monthly and want Lifetime instead.** In Hush, open Settings and press **Go Lifetime**. Buy Lifetime, paste the new key, then press **Manage** and stop the monthly plan so it doesn't renew. Your speakers, sets and settings stay as they are.

**I got a new computer.** On the old one, open Settings and remove the key. Then paste it into Hush on the new one. If the old computer is gone, free its place from the purchase page your receipt links to.

**I lost my key.** It is in the receipt email ("Hush Pro"). You can also sign in with your email on the purchase page to see it again.

**Does Pro need the internet?** Only now and then. Hush checks the key about once a day when you're online. Offline, a Lifetime key keeps working for 30 days and a Monthly key for 14.

**What happens when the free days or my monthly plan end?** Hush goes back to the free part. Nothing is deleted.

**Refunds.** Write within 14 days of buying and you'll be refunded. See [Help](https://hush-audio.vercel.app/support).

## Help

[Help and common fixes](https://hush-audio.vercel.app/support) · [Privacy](https://hush-audio.vercel.app/privacy) · [Terms](https://hush-audio.vercel.app/terms)

Found a problem? [Open an issue](https://github.com/aaroneliason/hush/issues) and say which computer and which speakers you have.

---

© 2026 Aaron Eliason. All rights reserved. This page holds the downloads for Hush; the app is not open source. Apple Music, AirPlay, Mac and macOS are trademarks of Apple Inc. Spotify is a trademark of Spotify AB. Windows is a trademark of Microsoft. Google Cast, Nest and Chromecast are trademarks of Google LLC. Hush is not affiliated with any of them.
