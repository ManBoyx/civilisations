**Français** · [English](#english)

# Civilisations

Bac à sable divin en temps réel (pygame) : trois civilisations évoluent du Moyen-Âge à nos jours (année finale 2026) sur une carte de 240×150 cases, avec ères, technologies, gouvernements, saisons, météo, catastrophes, armées et individus dotés d'une IA propre.

## Téléchargement
Rien d'autre à installer : prenez le fichier de votre système sur la [page des versions](https://github.com/ManBoyx/civilisations/releases/latest).

| Système | Fichier | Lancer |
|---|---|---|
| Windows 10 / 11 (64 bits) | `Civilisations-1.0.0-windows-x64.exe` | double-clic |
| Linux (x86_64) | `Civilisations-1.0.0-linux-x86_64.AppImage` | `chmod +x Civilisations-1.0.0-linux-x86_64.AppImage`, puis double-clic |
| Linux, sans AppImage | `Civilisations-1.0.0-linux-x86_64` | `chmod +x Civilisations-1.0.0-linux-x86_64`, puis `./Civilisations-1.0.0-linux-x86_64` |

Windows peut afficher « éditeur inconnu », car le programme n'est pas signé : « Informations complémentaires », puis « Exécuter quand même ». Sous Linux, il faut la glibc 2.35 ou plus récente (Ubuntu 22.04, Debian 12 et suivantes). `SHA256SUMS` permet de vérifier les fichiers.

Sur un écran plus petit que 1700×960, le jeu démarre en plein écran.

## Lancer depuis le code source
```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
./lancer.sh            # ou : .venv/bin/python main.py
```

## Commandes
| Touche | Action |
|---|---|
| `Espace` | pause / reprise |
| `1` à `6` | vitesse de simulation |
| `Tab` | civilisation suivante |
| `F` | suivre / ne plus suivre |
| `N` | afficher / masquer les noms |
| `W A S D` ou flèches | déplacer la vue |
| Molette | zoom centré sur le curseur (sur la carte) |
| `F11` | plein écran |
| `Échap` | quitter |

Fichiers : `sim.py` (moteur de simulation), `gfx.py` (rendu), `main.py` (interface et boucle).

## Licence
[MIT](LICENSE).

---

# English

# Civilisations

A real-time god-game sandbox (pygame): three civilizations evolve from the Middle Ages to the present day (end year 2026) on a 240×150 tile map, with eras, technologies, governments, seasons, weather, disasters, armies and individuals driven by their own AI.

## Download
Nothing else to install: get the file for your system from the [releases page](https://github.com/ManBoyx/civilisations/releases/latest).

| System | File | Run |
|---|---|---|
| Windows 10 / 11 (64-bit) | `Civilisations-1.0.0-windows-x64.exe` | double-click |
| Linux (x86_64) | `Civilisations-1.0.0-linux-x86_64.AppImage` | `chmod +x Civilisations-1.0.0-linux-x86_64.AppImage`, then double-click |
| Linux, without AppImage | `Civilisations-1.0.0-linux-x86_64` | `chmod +x Civilisations-1.0.0-linux-x86_64`, then `./Civilisations-1.0.0-linux-x86_64` |

Windows may show "unknown publisher" because the program is not signed: "More info", then "Run anyway". Linux needs glibc 2.35 or newer (Ubuntu 22.04, Debian 12 and later). `SHA256SUMS` lets you check the files.

On a screen smaller than 1700×960, the game starts in fullscreen.

## Run from source
```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
./lancer.sh            # or: .venv/bin/python main.py
```

## Controls
| Key | Action |
|---|---|
| `Space` | pause / resume |
| `1` to `6` | simulation speed |
| `Tab` | next civilization |
| `F` | follow / stop following |
| `N` | show / hide names |
| `W A S D` or arrows | move the view |
| Mouse wheel | zoom around the cursor (over the map) |
| `F11` | fullscreen |
| `Esc` | quit |

Files: `sim.py` (simulation engine), `gfx.py` (rendering), `main.py` (interface and loop).

## License
[MIT](LICENSE).
