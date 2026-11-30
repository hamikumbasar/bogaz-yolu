# Boğaz Yolu (Bosphorus Road)

*[Türkçe](README.md) | English*

A time-attack racing game set in Istanbul. It runs in the browser with nothing to install, and has two modes:

- **Boğaz Yolu:** Start at Eminönü. At the fork at the end of each stage, choose the European shore, the Asian shore or the bridge. Reach each checkpoint before time runs out and arrive at one of four different endings.
- **İstanbul Turu (Istanbul Tour):** A 7-stage loop that starts and ends at Cankurtaran — across the Galata Bridge and the Golden Horn, over the Bosphorus Bridge to the Asian side, along the Şile motorway and the E-5, then back to Europe under the sea through the Eurasia Tunnel.

**▶ Play:** https://hamikumbasar.github.io/bogaz-yolu/

**Stage select:** the **ETAP SEÇ** screen in the main menu lets you start either mode from any stage (← → mode, ↑ ↓ stage).
The starting time is scaled to the stage length. Runs started mid-route are practice runs and do not enter the high scores.

**New: İstanbul Turbo.** A 3D race on the real map of Istanbul (Three.js + OpenStreetMap data): https://hamikumbasar.github.io/bogaz-yolu/turbo/ — details in [`turbo/README.md`](turbo/README.md).

Plain HTML, CSS and JavaScript. All art, music and tracks were made for this project. The art is cartoon-style vector graphics drawn at the screen's native resolution, with Istanbul landmarks along the way: waterfront mansions, Rumelihisarı, the Maiden's Tower, Beylerbeyi Palace, ferries, simit sellers, tea gardens, both Bosphorus bridges, Hagia Sophia, Galata Tower, Çamlıca Tower and more.

## Boğaz Yolu route

Each run is 4 stages; at every fork, left goes to the European shore and right to the Asian shore (or the bridge).

```
                     Eminönü – Kabataş
                    ↙                 ↘
        Beşiktaş – Ortaköy       Üsküdar – Kuzguncuk
          ↙          ↘             ↙          ↘
 Bebek – Rumelihisarı    Boğaz Köprüsü    Beylerbeyi – Çengelköy
     ↙        ↘           ↙        ↘          ↙         ↘
Emirgan –     Fatih Sultan Mehmet    Kandilli –      Beykoz –
Sarıyer       Köprüsü                Kanlıca         Anadolu Kavağı
```

The journey starts in the morning and ends at sunset, with four endings: **Rumeli Lighthouse**, **sunset on the bridge**, **Kanlıca yoghurt** and **Yoros Castle**.

## Weather

Both modes can be driven in **fog**, **rain** (wet roads, longer braking, aquaplaning in puddles), at **night** (lit windows, street lights and an illuminated bridge) or with **random** weather.

## Rules

- Reach the next **checkpoint** before the timer runs out; each checkpoint adds time.
- Traffic includes dolmuş minibuses, taxis, buses, trucks, couriers, motorbikes and police cars with sirens. Rear-ending a vehicle at speed is a crash; a side-swipe only slows you down.
- Leaving the road slows you down; hitting trees, poles or buildings is a crash. Take sharp corners too fast and the car slides wide.
- Remaining seconds at the finish become bonus points. The top five scores are saved with your name.

## Controls

| Key | Action |
|---|---|
| ← → (or A D) | steer |
| ↑, Z, W or Space | accelerate |
| ↓, X or S | brake |
| R | radio station (three original stations, or off) |
| P / Esc | pause |
| M | sound on / off |
| K | use phone as steering wheel |
| F | full screen |

- **Gamepad:** left stick steers (analog), right trigger or A accelerates, left trigger or X brakes.
- **Phone / tablet:** on-screen steering, GAS and BRAKE; optional auto-gas and tilt steering.
- **Phone as a steering wheel:** scan the QR code from *Play with phone*, hold the phone sideways and turn it like a wheel. Pairing uses PeerJS; data flows directly between devices over WebRTC.
- Add `?tv` to the URL for TV or projector play.

## Development

```
python3 -m http.server      # then open http://localhost:8000
node tests/core.test.js     # track, physics, collisions, timing; a bot drives all 8 routes and the tour
```

- `src/track.js` — both modes: the 10 stages and fork network, the tour's 7 stages; seeded generation of curves, hills and roadside objects
- `src/core.js` — race rules (speed, steering, sliding, off-road, traffic, collisions, timer, fork choice), independent of rendering and tested in Node
- `src/bot.js` — attract-mode demo driver, also used in tests to balance time limits
- `src/render.js` — pseudo-3D road renderer (segment projection, fog, sprite scaling, tunnel walls)
- `src/art.js`, `src/endings.js` — vector art with size-based caching, time-of-day colors, ending scenes
- `src/audio.js` — engine sound, effects and original music for three radio stations
- `src/main.js` — screens, HUD, input (keyboard, touch, tilt, gamepad), high scores
- `src/remote.js`, `kumanda.html` — phone steering wheel

On every push to `main`, GitHub Actions runs the tests and deploys the site to GitHub Pages.

Built with AI-assisted development (Claude).

## License

Code is MIT licensed (`LICENSE`). The Fredoka font is under the SIL Open Font License (`src/fonts/OFL-fredoka.txt`). PeerJS and qrcode-generator are MIT licensed.
