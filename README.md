# Digital Addiction: Escape

A short text game for Android. You are stuck in a labyrinth built to hold your attention. Each of the four stages shows an urge and three plans. Pick the plan that beats the urge; wrong picks raise your Cognitive Load, and at 100% the labyrinth wins.

The game is plain HTML, CSS and JavaScript in `app/src/main/assets/`, shown in a WebView. It asks for no permissions and works offline.

## Play or change it

Open `app/src/main/assets/index.html` in any browser. The stages are in the `STAGES` list in `game.js`.

## Build the APK

The **Build Android APK** workflow builds a debug APK on every push to `main` and every pull request. Download `debug-apk` from the run's Artifacts section.
