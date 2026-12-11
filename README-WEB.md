# Older Assassin's — Web (navigateur)

Build Godot 4.3 Web, single-threaded (thread_support=false): NO COOP/COEP headers needed.
Works on GitHub Pages / itch.io / any static host as-is.

## Jouer localement
cd web && python3 -m http.server 8765
Puis ouvrir http://localhost:8765/ dans le navigateur.
(Ne pas ouvrir index.html en file:// — le navigateur bloque le wasm/pck.)

## Contrôles
- Clavier: flèches/WASD bouger, J ATK, U LOURD, I TIR, O GLISSE, K SAUT, Space ESQUIVE
- Tactile/souris: joystick + boutons à l'écran (touch émulé depuis la souris)

## Hébergement
- GitHub Pages: pousser le contenu de web/ (index.html à la racine), activer Pages. Aucun header spécial requis (single-thread).
- itch.io: uploader le zip, cocher "This file will be played in the browser".
- Taille: ~73 MB (wasm 34 MB + pck 39 MB) — premier chargement lent, ensuite cache navigateur.
