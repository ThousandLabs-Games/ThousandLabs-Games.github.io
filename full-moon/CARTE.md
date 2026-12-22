# Carte du code — Full Moon

| Sujet | Repère dans index.html |
|---|---|
| Nom, prix, version | `const APP =` |
| Licence, Pass, partage, sons, icônes | `Noyau commun`, clé unique `const CLE` (celle de New World) |
| Rôles, ordre de la nuit, victoire | `const ROLES`, objet `R` |
| Décors de nuit et de jour | `Scènes` |
| Meneur humain | `ECRANS.mene`, `tableau`, `HIST` (retour en arrière) |
| Narrateur vocal | `dire =`, écran `appel` |
| Écrans et guide | `ECRANS.` |

À chaque changement visible : `version` dans `APP`, `ECRANS.regles`, README, `CACHE` dans `sw.js`.
Pièges : les clés de stockage `tg_*` sont communes à tous les jeux du site, ne jamais les renommer. L'identifiant commence par NW : c'est voulu, les codes se font dans Thousand Admin avec New World.
Mise en ligne : GitHub Pages, branche `main`.
