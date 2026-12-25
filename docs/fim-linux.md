# Linux — File Integrity Monitoring (FIM)

**Objectif :** détecter les changements sur un répertoire de données surveillé.

Le répertoire `/opt/company-data` a été configuré pour une surveillance temps réel via `syscheck`.

## Configuration de l'agent Linux

[Extrait XML de la configuration réelle](../configs/wazuh/agent/fim-linux.xml), relevé dans `/var/ossec/etc/ossec.conf`. Il ne s'agit pas d'un fichier de configuration complet ; intégrer les paramètres uniquement dans le bloc `<syscheck>` existant.

| Paramètre | Valeur | Rôle |
|---|---|---|
| `disabled` | `no` | Active la surveillance d'intégrité |
| `frequency` | `43200` | Analyse périodique toutes les 12 heures |
| `directories` | `/opt/company-data` avec `realtime="yes"` | Surveillance des changements en temps réel sur ce répertoire |
| `scan_on_start` | `yes` | Lance une analyse au démarrage de l'agent |

La portion fournie contient aussi les répertoires standards `/etc,/usr/bin,/usr/sbin` ; ils ne font pas partie du scénario étudié et ne sont pas repris dans l'extrait ciblé.

## Test effectué

| Action sur `test.txt` | Règle native Wazuh | Niveau | Horodatage affiché le 20 déc. 2026 | État de la preuve |
|---|---|---:|---|---|
| Création | À confirmer | — | — | Décrite dans le test initial ; preuve visuelle non disponible |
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

Un changement de fichier peut être normal. Le triage doit examiner le chemin, le type d'événement, les métadonnées et le contexte des modifications autorisées disponibles. Les captures confirment la remontée de la modification et de la suppression, pas la détection systématique d'une activité malveillante.

À compléter : tester le comportement hors du périmètre surveillé.
