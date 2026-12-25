# Linux — File Integrity Monitoring (FIM)

**Objectif :** détecter les changements sur un répertoire de données surveillé.

Le répertoire `/opt/company-data` a été configuré pour une surveillance temps réel via `syscheck`.

## Test effectué

| Action sur `test.txt` | Résultat documenté |
|---|---|
| Création | Événement Wazuh distinct |
| Modification | Événement Wazuh distinct |
| Suppression | Événement Wazuh distinct |

## Interprétation et limites

Un changement de fichier peut être normal. Le triage doit examiner le chemin, le type d'événement, les métadonnées et le contexte des modifications autorisées disponibles. Le test montre la remontée des trois types de changement, pas la détection systématique d'une activité malveillante.

À compléter : publier le fragment exact de configuration FIM, les IDs et extraits d'événements anonymisés, puis tester le comportement hors du périmètre surveillé.
