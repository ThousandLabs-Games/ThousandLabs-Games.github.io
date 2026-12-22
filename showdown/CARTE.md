# Carte du code — Showdown

| Sujet | Repère dans index.html |
|---|---|
| Nom, prix, prix du Pass | `const APP =` |
| Licence, Pass, partage, sons, icônes | `Noyau commun` |
| Arène, manettes, effets | `function Arene` |
| Blades (armes, équilibre) | `const ARMES`, `function jouerLames` |
| Crossfire, Ring Out, Lightlines, Overdrive | `jouerTirs`, `jouerVide`, `jouerTraces`, `jouerSurcharge` |
| Standoff | `const GESTES`, `function jouerFace` |
| Liste des duels | `const DUELS` |
| Échelle, tournoi, gages | `const ECHELLE`, `function creerTournoi`, `const GAGES` |
| Écrans et guide | `ECRANS.` |

À chaque changement visible : `version` dans `APP`, `ECRANS.regles`, README, `CACHE` dans `sw.js`.
Pièges : les clés de stockage `tg_*` sont communes à tous les jeux du site, ne jamais les renommer.
Mise en ligne : GitHub Pages, branche `main`.
