# Architecture

Incipit est une appli Electron : une partie Node (le processus principal), deux pages (le panneau et le lecteur) et un
moteur Python lancé par uv. Ce document suit un cours depuis le dépôt des photos jusqu'au fichier fini.

## Les morceaux

| Morceau | Fichiers | Rôle |
|---|---|---|
| Processus principal | `src/main.js` | la fenêtre, les liens externes, l'instance unique, l'ouverture des `.incipit` |
| Plate-forme | `src/app/platform.js` | ce qui change entre Windows, macOS et Linux : uv, Claude Code, PATH, arrêt des processus |
| Réglages | `src/app/config.js` | `config.json`, les clés chiffrées par le système (voir [securite.md](securite.md)) |
| Module Cours, partie Node | `src/modules/cours/main.js`, `lib.js`, `runner.js` | brouillon, lancement du moteur, bibliothèque, révisions |
| Panneau | `src/renderer/` + `src/modules/cours/cours.js` | la page de la fenêtre principale |
| Lecteur | `src/modules/cours/lecteur*.js`, `lecteur.html` | une grande fenêtre pour lire un cours : quiz, fiche, cartes, TP, IDE, sources |
| IDE | `src/modules/cours/ide*.js` | compiler, lancer et suivre pas à pas le code des exemples |
| Moteur Python | `src/modules/cours/engine/` | écrire le cours, la fiche, le TP, les cartes, et le PDF |
| Tuteur | `src/ai/companion.js`, `src/ai/ai.js` | répond aux questions dans le lecteur (Claude Code, sinon Gemini) |
| Partage | `src/modules/cours/partage.js`, `src/app/zip.js` | le fichier `.incipit` (voir [format-incipit.md](format-incipit.md)) |

## D'une photo à un cours

1. **Dépôt.** Le panneau (`cours.js`) reçoit les fichiers glissés et demande `addPaths`. Le processus principal les **copie**
   dans un brouillon (`<données>/cours/workspace/_brouillon/sources`) : les originaux ne bougent jamais. Au plus 200 fichiers,
   300 Mo chacun.
2. **Lancement.** `generate` vérifie la demande, puis `runner.js` lance le moteur (un seul à la fois) :
   `uv run --script engine/<script>.py …`, dans le dossier du moteur. Les clés passent par des variables d'environnement
   `INCIPIT_*` (`engineEnv()` dans `main.js`), jamais par la ligne de commande ni par un fichier.
3. **Progression.** Le moteur écrit une ligne par événement sur sa sortie : `[pct] phase`, `. message`, ou `@{json}` (appels
   aux modèles, jetons consommés). `runner.js` les lit et les envoie au panneau (`mod:cours:run`). Chaque passage laisse un
   journal (les 8 derniers sont gardés).
4. **Les étapes.**
   - `generator.py` : chaque photo est transcrite par un modèle (en cache dans `.transcriptions`), le texte des PDF est extrait
     sur place, puis le cours est rédigé. Le format 2 est relu et borné par `v2.py`.
   - Les blocs ```` ```schema ```` deviennent des SVG (`schemas-cours.js` et `schemas/`).
   - `md2pdf.py` imprime le PDF avec Chrome, Chromium ou Edge sans fenêtre.
   - `exercices.py` fait la fiche de révision, le TP noté et les flash cards en un seul appel.
5. **Rangement.** Le cours va dans `<destination>/<Matière>/<Type> - <Titre>/` (par défaut `Documents/Cours`), avec ses
   fichiers compagnons (`lib.companions`) :

   ```
   CM - Titre.md          le cours
   CM - Titre.pdf
   CM - Titre_fiche.md    (+ .pdf)
   CM - Titre_sujet.md    (+ .pdf)
   CM - Titre_cartes.md
   CM - Titre_TP.bat      (_TP.command sous macOS, _TP.sh sous Linux)
   .tp/…_cartes.json, .tp/…_exercices.json
   _img/<titre>/…
   ```

   Le brouillon devient `workspace/<matière>/<type>-<titre>/sources`, pour pouvoir réécrire le cours plus tard.
6. **Annuler** tue tout l'arbre de processus du moteur (`platform.killTree`).

## Le lecteur

Une fenêtre à part (`lecteur.js`) avec son propre preload (`lecteur-preload.js`, qui expose `window.lecteur`).

- **Préparer un cours** : `engine/lecteur.py` découpe le cours en chapitres, sans réseau ni modèle. Le résultat est gardé en
  cache, et refait seulement si le cours ou le script changent.
- **Un seul canal** `lecteur`, avec une opération en argument (`course`, `ide`, `progress`, `questions`, `stats`…). Il
  n'appelle le module Cours que par une liste fermée de canaux (`SITE` dans `lecteur.js`), qui exclut les réglages et les clés.
- **Fichiers d'état** dans le dossier de données : `lecteur-progression.json`, `lecteur-questions.json`,
  `lecteur-activite.json`, `lecteur-last.json`.
- **Scripts de la page** : `lecteur-ui.js` (chapitres), `lecteur-plus.js` (quiz, fiche, cartes, TP, réécriture),
  `lecteur-ide.js` (Monaco et terminal), `lecteur-sources.js`, `lecteur-questions.js`, `lecteur-vocab.js`, `lecteur-stats.js`,
  `lecteur-serie.js`, `lecteur-nav.js`, `lecteur-pile.js`. Chacun se décrit en tête de fichier.

## L'IDE

- Le code des exemples est écrit dans `<temp>/incipit-ide/<id>` et lancé avec **les compilateurs de l'utilisateur**,
  trouvés dans le PATH (`ide-langs.js` décrit les langages).
- **Limites de temps** : 5 min pour lancer, 120 s pour compiler, 60 s et 400 étapes pour le pas à pas.
- **Pas à pas** : gdb pour C/C++ (`ide-gdb.js`), `ide-trace.py` pour Python, JDI pour Java (`ide-java.js`, `HitoTrace.java`),
  l'inspecteur de Node pour JavaScript (`ide-js.js`), netcoredbg pour C# (`ide-cs.js`, téléchargé après un clic).
- Un langage manquant s'installe par `winget` (Windows), après un clic.
- Fermer le lecteur arrête l'IDE.

## Le reste du module

| Fichier | Rôle |
|---|---|
| `revise.js` | les flash cards du jour, en répétition espacée |
| `serie.js`, `serie-ui.js` | la série du jour (1 chapitre, 1 quiz, 10 cartes ou 15 min de lecture) et sa flamme |
| `ressources.js` | « Pour aller plus loin » : Claude Code cherche et vérifie des vidéos et des pages, gardées en cache |
| `vendor.js` | KaTeX et Mermaid, téléchargés une fois pour le PDF et le lecteur |
| `schemas/` | les schémas (arbres, courbes, graphes, UML, pile mémoire…) en SVG |

## Les canaux entre pages et processus principal

- **Panneau** : `window.api.mod().invoke(nom)` → `mod:cours:<nom>`. Le preload n'accepte que des noms `[\w-]{1,40}` et le
  processus principal ne répond qu'à sa propre fenêtre. Les canaux sont déclarés par `handle(…)` dans `modules/cours/main.js`.
- **Lecteur** : `lecteur`, plus `companion-ask` et `companion-cancel` pour le tuteur.
- **Autres** : `open-url` (liens `https` seulement), `sound` (ne fait rien dans Incipit).

Ajouter un canal : le déclarer dans `modules/cours/main.js`. Pour que le lecteur puisse l'appeler, l'ajouter à `SITE` dans
`lecteur.js`, et jamais un canal qui lit ou écrit des réglages ou des clés.
