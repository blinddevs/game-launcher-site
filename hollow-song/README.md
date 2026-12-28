# Hollow Song

- File: `index.html` (single file, open it in any browser)
- What it is: An echolocation adventure: you are the last Echo, singing into a dark maze, and the world answers in sound.
- Author: Brian Ndungu
- Source: https://github.com/briandungu/hollow-song
- Licence: MIT (see LICENSE in this folder)
- Changed here: Bundled its seven ES modules, style.css and icon into the one html file. One helper name (clamp) existed in two modules, so the copy in game.js is renamed clampGame. No game logic changed.
- Note: The service worker and web manifest are left out; that only affects installing it as an app, not playing it.
- Sound: generated in the browser with WebAudio, nothing external.
- Speech: announces through an aria-live region, so a screen reader speaks the game.
