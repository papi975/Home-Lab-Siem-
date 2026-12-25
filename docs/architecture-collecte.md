# Architecture, dimensionnement et collecte

## Environnement

| Composant | Configuration documentée |
|---|---|
| SIEM | Wazuh 4.9.2, single-node déployé avec Docker Compose |
| Hôte principal | Windows 11, 16 Go de RAM, Docker Desktop / WSL2 |
| Agent Windows | Windows 11, Wazuh Agent et Sysmon (profil SwiftOnSecurity) |
| Agent Linux | Ubuntu sous WSL2 sur un ThinkPad |
| Ressources WSL2 | 6 Go de RAM maximum, 4 processeurs |
| Paramètre indexer | `vm.max_map_count=262144` |

Les configurations Docker Compose exactes ne sont pas incluses. Le [fichier .wslconfig](../configs/wsl/.wslconfig) et le [fragment de collecte Sysmon](../configs/wazuh/agent/sysmon-eventchannel.xml) sont disponibles.

## Collecte Windows

L'agent Windows a été enrôlé et déclaré actif dans Wazuh. Sysmon alimente le canal `Microsoft-Windows-Sysmon/Operational`, collecté via le format `eventchannel`. Le journal Windows Security fournit les événements d'authentification et de gestion de comptes décrits dans [les dashboards](dashboards.md).

## Triage de l'alerte 92213

| Élément | Observation |
|---|---|
| Signal | Alerte Wazuh 92213, niveau 15 : exécutable déposé dans un répertoire souvent utilisé par des logiciels malveillants |
| Contexte | Extraction de l'archive Sysmon par l'administrateur du laboratoire |
| Conclusion de triage | Activité d'administration connue, considérée bénigne dans ce contexte |
| Suite | Une exception étroite reste à concevoir et à valider |

Une activité légitime peut correspondre à un comportement couvert par une règle de sécurité. Le niveau d'alerte n'est donc pas à lui seul une preuve de compromission. Une exception ne doit pas neutraliser la détection pour tous les exécutables ou tous les répertoires ; elle doit être testée avec un cas légitime et un cas suspect de contrôle.

## Limites

- Les versions exactes des agents, de Sysmon et du profil ne sont pas encore consignées.
- Les captures d'écran brutes montraient des identifiants locaux ; les résultats sont résumés sans ces identifiants.
- Le réseau WSL2 introduit une traduction d'adresse susceptible de fausser l'attribution d'une source SSH. Voir [Active Response](active-response.md).
