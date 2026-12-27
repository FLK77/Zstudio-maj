# Mises à jour de ZStudio

ZStudio lit ce dépôt pour savoir si une version plus récente existe. Il n'y a rien à télécharger ici à la main : ouvre ZStudio et clique sur **Installer la mise à jour**.

- `derniere.json` : numéro de la dernière version et empreinte de contrôle.
- Les branches `v…` : l'installateur Windows, coupé en morceaux que ZStudio réassemble et contrôle.

## Logiciels libres inclus

L'installateur contient [FFmpeg 7.1.1](https://ffmpeg.org) (licence GPL v3), lancé comme programme séparé. Son [code source](https://ffmpeg.org/releases/ffmpeg-7.1.1.tar.xz) est public, et le programme vient de [cette version](https://github.com/GyanD/codexffmpeg/releases/tag/7.1.1). Il contient aussi [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT), [Electron](https://www.electronjs.org) (MIT) et [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Apache 2.0). Leurs licences sont installées avec ZStudio.
