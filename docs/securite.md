# Modèle de sécurité

Ce que l'appli protège, comment, et ce qu'elle ne protège pas. Pour signaler une faille : [SECURITY.md](../SECURITY.md).

## Les clés API

- **Stockage** : `config.json` dans le dossier de données. Les clés y sont chiffrées par le système avec `safeStorage`
  d'Electron (Windows : DPAPI, macOS : trousseau, Linux : gnome-keyring ou KWallet), sous la forme `"enc:…"`. Une clé collée
  en clair est chiffrée au chargement suivant (`src/app/config.js`). Sans trousseau sous Linux, Electron ne peut pas
  chiffrer : la clé reste lisible dans `config.json`.
- **Jamais dans la page** : le panneau ne reçoit que des indicateurs (`nimKeySet`, `geminiKeySet`…), jamais la valeur
  (`settingsView()` dans `modules/cours/main.js`). Le lecteur ne peut appeler aucun canal de réglages (`SITE` dans `lecteur.js`).
- **Vers le moteur** : par variables d'environnement `INCIPIT_*` du seul processus du moteur (`engineEnv()`), jamais en
  argument de ligne de commande (visible par les autres programmes) ni dans un fichier. Les `INCIPIT_*` hérités sont d'abord
  effacés.
- **Envoyées seulement au fournisseur choisi** : NVIDIA, Google (Gemini), Anthropic, OpenAI ou OpenRouter.

## Les pages (panneau et lecteur)

- Les fenêtres gardent les réglages sûrs d'Electron par défaut (isolation du contexte, pas de Node dans la page, bac à
  sable). Le seul passage est le preload, qui expose une liste fermée de fonctions (`src/renderer/preload.js`,
  `src/modules/cours/lecteur-preload.js`).
- **Canaux** : le preload du panneau n'accepte que les noms `[\w-]{1,40}`, préfixés `mod:cours:`. Le processus principal ne
  répond qu'à sa propre fenêtre.
- **Liens** : jamais ouverts dans l'appli. Les nouvelles fenêtres sont refusées, la navigation hors `file:` est bloquée, et
  les liens `http(s)` partent dans le navigateur. `open-url` n'accepte que `https://`.
- **CSP** : le panneau n'autorise que ses propres fichiers. Le lecteur autorise en plus `unsafe-eval` et les miniatures YouTube (`i.ytimg.com`).
- **Linux** : l'AppImage démarre avec `--no-sandbox` (le bac à sable de Chromium ne peut pas s'y installer), de même avec
  `INCIPIT_NO_SANDBOX=1`.

## Le code qui s'exécute sur le PC

C'est **voulu**, et ce n'est pas isolé :

- **IDE du lecteur** : les exemples sont compilés et lancés avec les compilateurs de l'utilisateur et ses droits, dans
  `<temp>/incipit-ide/`, avec des limites de temps.
- **TP** : le code de l'élève et les tests du TP tournent avec `uv run`, limités à 10 s.
- **Moteur Python** : lancé par uv avec ses dépendances, installées toutes seules.

Conséquence : **un cours importé peut exécuter du code** quand on lance son TP ou ses exemples. L'import le signale, et le
README dit de n'importer que des cours de gens de confiance.

## Les fichiers `.incipit`

Tout est vérifié avant la confirmation : chemins, tailles, types de fichiers, appartenance au cours. Aucun script ni
exécutable n'est accepté. Détails : [format-incipit.md](format-incipit.md).

## Le réseau

| Destination | Quand |
|---|---|
| API du fournisseur choisi (NVIDIA, Google, Anthropic, OpenAI, OpenRouter) | écrire un cours, catalogue des modèles |
| `api.anthropic.com/api/oauth/usage` | quota de l'abonnement Claude (`src/app/usage.js`) |
| Claude Code (programme à part) | tuteur, « Pour aller plus loin », rédaction avec l'abonnement |
| YouTube (oEmbed, pages, miniatures) | « Pour aller plus loin » |
| `cdn.jsdelivr.net`, `registry.npmjs.org` | KaTeX et Mermaid, une seule fois (`vendor.js`) |
| `github.com/Samsung/netcoredbg` | débogueur C#, seulement après un clic |
| `winget` | installer un langage, seulement après un clic |
| `127.0.0.1` | page du TP, débogueur JavaScript : local |

uv est fourni dans l'installateur : rien n'est téléchargé pour lui au lancement.

## Le dépôt

- La branche `main` est protégée : pas de suppression ni de réécriture d'historique, et les pull requests doivent être
  approuvées. Les tags `v…` (qui publient les installateurs) ne peuvent être créés, modifiés ou supprimés que par le
  mainteneur.
- La détection des secrets refuse un envoi qui contient une clé. Dependabot surveille les dépendances.
- L'intégration continue (`.github/workflows/build.yml`) n'a que les droits de lecture, sauf l'étape `release`, qui
  peut écrire une release et ne tourne que sur un tag `v…`.
