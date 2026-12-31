# Muffin Quest

[Play Muffin Quest](https://conet.github.io/html-games/muffin-quest/) in a WebGPU browser. The first visit may reload once while the game sets up its service worker.

The compiled game lives in a GitHub Release because its two largest files exceed Git's upload limit. To update the game, upload the static website ZIP named `muffin-quest-web-X.Y.Z.zip` to the release tagged `muffin-quest-vX.Y.Z`. Put `index.html` at the archive root and enable Unreal's **Inject isolation headers** option.

Update `release.sha256` with the new SHA-256 checksum and filename. Pushing that change to main publishes both games together. The Pages workflow verifies the archive before deploying and leaves Duck Lake in its own folder.
