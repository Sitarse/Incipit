# Contribuer à Incipit

Merci de ton intérêt ! Quelques règles simples.

## Avant tout

- **Licence** : Incipit est sous [PolyForm Noncommercial 1.0.0](LICENSE.md). En proposant une contribution, tu acceptes
  qu'elle soit publiée sous cette licence.
- **Faille de sécurité** : pas d'issue publique, voir [SECURITY.md](SECURITY.md).
- **Comportement** : le [code de conduite](CODE_OF_CONDUCT.md) s'applique partout (issues, pull requests, discussions).

## Signaler un bug ou proposer une idée

Ouvre une issue avec le modèle qui correspond (bug ou idée). Cherche d'abord si elle existe déjà.

## Proposer une modification

1. Pour un gros changement, ouvre d'abord une issue pour en parler : ça évite de travailler pour rien.
2. Fais un fork, puis une branche à partir de `main`.
3. Installe et lance le projet (voir « Depuis les sources » dans le [README](README.md)).
4. Vérifie que tout passe :
   ```
   npm test
   npm run smoke
   ```
5. Ouvre une pull request vers `main` en expliquant ce qui change et pourquoi. Elle doit être approuvée avant d'être fusionnée.

## Style

- Le code et les textes de l'appli sont en français.
- Ce qui dépend du système (Windows, macOS, Linux) va dans `src/app/platform.js`.
- `src/modules/cours/partage.js` et `src/app/zip.js` sont partagés avec Hitodama : ne change pas le format `.incipit` sans
  en parler d'abord dans une issue.
