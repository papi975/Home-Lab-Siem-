# Linux — File Integrity Monitoring (FIM)

**Objectif :** détecter les changements sur un répertoire de données surveillé.

Le répertoire `/opt/company-data` a été configuré pour une surveillance temps réel via `syscheck`.

## Test effectué

| Action sur `test.txt` | Règle native Wazuh | Niveau | Horodatage affiché le 20 déc. 2026 | État de la preuve |
|---|---|---:|---|---|
| Création | À confirmer | — | — | Décrite dans le test initial ; capture à compléter |
| Modification | 550 | 7 | 14:39:17.512 | Confirmée |
| Suppression | 553 | 7 | 14:42:04.624 | Confirmée |

## Preuves de modification et de suppression

![Alerte FIM 550 : modification du fichier de test](evidence/fim-modified-550.png)

*Modification en mode temps réel, avec changement de taille, date de modification et empreintes MD5, SHA-1 et SHA-256.*

![Détails des attributs avant et après modification du fichier](evidence/fim-modified-attributes.png)

*La taille passe de 13 à 17 octets. Les empreintes avant et après sont différentes ; le chemin et l'horodatage sont visibles.*

![Alerte FIM 553 : suppression du fichier de test](evidence/fim-deleted-553.png)

*Environ 2 min 47 s plus tard, Wazuh remonte la suppression du même chemin en mode temps réel.*

Captures originales recadrées et identifiants locaux occultés avec des rectangles opaques. Les champs techniques visibles n'ont pas été modifiés.

## Interprétation et limites

Un changement de fichier peut être normal. Le triage doit examiner le chemin, le type d'événement, les métadonnées et le contexte des modifications autorisées disponibles. Le test montre la remontée des trois types de changement, pas la détection systématique d'une activité malveillante.

À compléter : publier la preuve de création et le fragment exact de configuration FIM, puis tester le comportement hors du périmètre surveillé.
