# SportAI — Tennis & Football Analysis

**AI sports analysis that runs entirely in the browser.** Upload a match or training clip and SportAI tracks players, the ball and body pose on your device — no video is uploaded.

![SportAI promo](assets/promo.gif)

**Live app:** https://sportai-five.vercel.app · **Stack:** React 19 · TypeScript · Vite · MediaPipe (Pose Landmarker, Object Detector / EfficientDet-Lite2) · Vitest · Vercel

> Screenshots use the app's built-in demo mode. Demo data is **simulated** and labelled as such in the app.

## Football

### Match video analysis
- **Player & ball detection** on every frame with MediaPipe Object Detector (EfficientDet-Lite2).
- **Automatic team split** by shirt colour; referees and keepers in odd kits are set aside. Team names are editable.
- **Ball possession** — possession %, a possession strip over time, turnovers and the longest spell. A new owner must keep the ball for several frames, so passes that brush past an opponent are not counted as turnovers.
- **Blind spots** — while a team defends, the areas of its own half where an opponent stands with no defender nearby, ranked by zone and highlighted on the pitch map.
- **Space control map** (nearest player / Voronoi), **ball heatmap** and ball thirds.
- **Team shape** (width, depth, compactness) and **pressure** near the ball.
- **Tactical tips** in Indonesian.

| Possession & overview | Blind spots |
|---|---|
| ![](assets/screenshots/football-analysis.png) | ![](assets/screenshots/football-blind-spots.png) |
| **Space control** | **Ball heatmap** |
| ![](assets/screenshots/football-space-control.png) | ![](assets/screenshots/football-ball-heatmap.png) |

### Live match scorer
- Half clock with stoppage time (`45+2'`) that keeps running across page reloads, half-time and full-time.
- Possession timer, goals, shots on/off target, corners, fouls, offsides, yellow and red cards with optional player names.
- Stats table and minute-by-minute timeline, undo.

| Scorer | Stats & timeline |
|---|---|
| ![](assets/screenshots/football-scorer.png) | ![](assets/screenshots/football-scorer-stats.png) |

## Tennis

- **Swing analysis** with MediaPipe Pose Landmarker: stroke detection from wrist speed, forehand / backhand / overhead, elbow at contact, knee bend, shoulder–hip separation, consistency score, skeleton overlay synced to the video and coaching tips.
- **Match scorer** with full tennis rules: deuce/advantage or no-ad, tiebreak at 6–6, best of 1/3/5, correct serve rotation, aces, winners, errors, break points and a momentum chart.

| Swing analysis | Swing chart |
|---|---|
| ![](assets/screenshots/tennis-swing.png) | ![](assets/screenshots/tennis-swing-chart.png) |
| **Tennis scorer** | **History** |
| ![](assets/screenshots/tennis-scorer.png) | ![](assets/screenshots/history.png) |

## Mobile

<p>
  <img src="assets/screenshots/mobile-football.png" width="300" alt="Football analysis on a phone" />
  <img src="assets/screenshots/mobile-tennis.png" width="300" alt="Tennis analysis on a phone" />
</p>

## Engineering highlights

- **Privacy by design:** all inference runs client-side (WebAssembly + GPU delegate with CPU fallback). Models and the WASM runtime are self-hosted, so no CDN is needed.
- **Pure, tested analytics:** the tennis scoring engine, football clock/event engine, swing analysis and tactical analysis are plain TypeScript functions with unit tests.
- **Honest measurements:** positions are measured in the camera image (no pitch calibration), so distances are reported as a share of the frame, not metres.
- Security headers and long-lived caching for model files on Vercel.

## Preview gallery

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Source code

The source code lives in a private repository. This repository is the public showcase.

## Credits

- [MediaPipe](https://github.com/google-ai-edge/mediapipe) Pose Landmarker and Object Detector (EfficientDet-Lite2) models and the Tasks Vision runtime — © Google, Apache License 2.0.

© 2026 Alvin Ahmad
