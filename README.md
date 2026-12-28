# Aangan Games

Classic Indian games in 3D that run in the browser. They're built with [Three.js](https://threejs.org), and every texture, model and sound is generated in code.

Play: https://parthajy.github.io/games/

| Game | Status |
|---|---|
| [Chaupar Ludo](https://parthajy.github.io/games/ludo/) | Playable: pass-and-play, against the computer, or online with friends (peer-to-peer through PeerJS) |
| [Moksha Patam](https://parthajy.github.io/games/snakes/) (Snakes & Ladders) | Playable: life-size characters on a giant courtyard board, with ladders, cobras, and online play |
| Saanp (Snake) | Coming soon |
| Mithai Drop (falling blocks) | Coming soon |

Every game is a single static HTML file, with no build step. To run the site locally:

```sh
python3 -m http.server 8000
```
