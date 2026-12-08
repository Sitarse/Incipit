# Sécurité

## Signaler une faille

**N'ouvre pas d'issue publique** pour une faille : tout le monde pourrait la lire avant qu'elle soit corrigée.

Utilise le signalement privé de GitHub : onglet **Security** → **Report a vulnerability**
(https://github.com/Sitarse/Incipit/security/advisories/new). Seul le mainteneur voit le message.

Indique si possible :
- la version d'Incipit et le système (Windows, macOS, Linux) ;
- ce qui se passe, et comment le reproduire ;
- ce qu'un attaquant pourrait en faire.

Tu reçois une réponse dès que possible. Une fois la faille corrigée, elle peut être publiée avec ton nom, si tu le souhaites.

## Versions suivies

Seule la dernière version publiée (onglet Releases) reçoit les correctifs.

## Ce qui compte comme une faille

Par exemple : une clé API lisible par un autre programme ou envoyée ailleurs qu'au fournisseur choisi, un fichier `.incipit`
qui exécute du code ou écrit hors de son dossier **avant** la confirmation d'import, une page du lecteur qui accède à des
fichiers qu'elle ne devrait pas voir.

Ne compte pas : un TP d'un cours importé qui exécute du code une fois lancé. C'est prévu, et le README prévient de n'importer
que des cours de gens en qui tu as confiance.
