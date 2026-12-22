# Site Thousand Labs Games

https://thousandlabs-games.github.io/

- `index.html` : la page. Adresses des jeux : `const ADR`.
- `scene.js` : la mer au couchant et les trois îles en 3D, avec leur caméra et leur mer.
- `iles/` : les îles modélisées dans Blender, lumière calculée d'avance (`-g` grand écran, `-m` téléphone).
- `icones/` : icônes des fiches de jeux. Une adresse finissant par `#showdown`, `#full-moon` ou `#new-world` ouvre directement la fiche.
- `moteur/` : three.js (licence MIT). `polices/`, `captures/` : fichiers de la page.

Sans serveur, sans publicité, sans suivi. Les images `captures/nuit-*.webp` remplacent la 3D si elle ne peut pas s'afficher.

`showdown/` et `full-moon/` sont les deux jeux hébergés avec le site. New World a son propre dépôt.

`sources/iles/` : les scripts Blender qui fabriquent les îles.
