# Le format `.incipit` (version 1)

Un cours entier dans un seul fichier, lu et écrit à l'identique par Incipit et par Hitodama. Le code de référence est
`src/modules/cours/partage.js` (le format) et `src/app/zip.js` (l'archive) ; les deux sont testés dans
`tests/partage.test.js` et `tests/zip.test.js`.

## Contenu

Une archive zip ordinaire (noms en UTF-8), qui contient :

| Fichier | Obligatoire | Contenu |
|---|---|---|
| `incipit.json` | oui | le manifeste |
| `<Type> - <Titre>.md` | oui | le cours |
| `<Type> - <Titre>.pdf` | non | son PDF |
| `<Type> - <Titre>_….md` / `.pdf` | non | fiche (`_fiche`), sujet (`_sujet`), cartes (`_cartes`) |
| `.tp/<Type> - <Titre>_….json` | non | cartes (`_cartes.json`) et TP (`_exercices.json`) |
| `_img/…` | non | les images du cours |

Le manifeste :

```json
{
  "format": 1,
  "from": "incipit",
  "matiere": "Algorithmique",
  "type": "CM",
  "titre": "Arbres binaires"
}
```

- `format` : entier, 1 aujourd'hui. Une version plus récente que celle de l'appli est refusée avec un message.
- `from` : l'appli qui a écrit le fichier (`incipit` ou `hitodama`), 40 caractères au plus.
- `type` : un type de cours connu (`lib.getType`), sinon le fichier est refusé.

## Ce que l'import vérifie

Tout est contrôlé **avant** la fenêtre de confirmation, et un fichier qui ne passe pas est refusé en entier :

- **Archive** (`zip.read`) : pas de chemin absolu, pas de `..`, pas de nom interdit par Windows, pas de lien symbolique,
  pas d'archive chiffrée, pas de doublon ; chaque fichier est vérifié par sa somme de contrôle (CRC).
- **Tailles** : 500 fichiers, 96 Mo par fichier et 256 Mo au total au plus (une archive qui gonfle à l'ouverture est refusée).
- **Types** : seulement `.md`, `.pdf`, `.json` et des images (`.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.webp`, `.heic`),
  jamais un script ni un exécutable.
- **Noms** : chaque fichier doit appartenir au cours (le cours, ses compagnons, `.tp/` ou `_img/`).
- **Écriture** : chaque fichier est posé dans le dossier du cours et nulle part ailleurs (`lib.isInside`).

Le lanceur de TP (`_TP.bat`, `.command` ou `.sh`) n'est **jamais** dans l'archive : `pack` le laisse de côté, et `unpack`
refuse ces extensions. Un cours qui contient un TP (`.tp/…_exercices.json`) est signalé dans la fenêtre de confirmation,
car son code s'exécutera sur le PC.

## Changer le format

Le format est partagé avec Hitodama. Toute modification doit :

1. rester lisible par l'autre appli, ou bien augmenter `FORMAT` (l'ancienne appli refusera alors poliment le fichier) ;
2. être faite à l'identique dans `partage.js` et `zip.js` des deux applis ;
3. être couverte par `tests/partage.test.js` et décrite ici.
