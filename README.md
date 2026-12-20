# 🛡️ Home-Lab SIEM : Déploiement Wazuh & Télémétrie Sysmon

## 🎯 Objectif du projet
Ce projet consiste à déployer, configurer et administrer un **Mini-SOC opérationnel** en local afin de centraliser et d'analyser la télémétrie d'un poste de travail Windows 11. L'objectif est de maîtriser l'architecture d'ingestion d'un SIEM/EDR open-source (**Wazuh**) couplé à une visibilité système granulaire (**Sysmon**), préalable indispensable à l'ingénierie de détection (création de règles Sigma/Wazuh et filtrage des faux positifs).

## Stack technique déployée
SIEM / EDR : Wazuh v4.9.2 (Manager, Indexer OpenSearch, Dashboard) déployé via Docker Compose.

Endpoint surveillé : Poste de travail Windows 11 (PC-Windows11).

Télémétrie avancée : Microsoft Sysinternals Sysmon configuré avec le profil communautaire SwiftOnSecurity.

## ⚙️ Dimensionnement & Optimisation des ressources
L'exécution d'une stack OpenSearch/Wazuh sur un poste de travail doté de 16 Go de RAM nécessite un cadrage strict des ressources allouées à l'hyperviseur WSL2 et au noyau Linux afin d'éviter toute saturation mémoire (OutOfMemoryError) :

Plafonnement de la mémoire WSL2 (configs/.wslconfig) :
Allocation dédiée de 6 Go de RAM et 4 vCPU pour les conteneurs Docker, préservant 10 Go de mémoire fluide pour le système hôte Windows 11

Ajustement du noyau Linux pour OpenSearch :
Augmentation de la limite de zones de mémoire virtuelle mappées dans la distribution docker-desktop : sysctl -w vm.max_map_count=262144

## 🔍 Configuration de la télémétrie (Sysmon + Wazuh)
Les journaux Windows natifs (Security, System, Application) étant insuffisants pour détecter finement les techniques post-exploitation (exécution en mémoire, création de processus enfants, injections), Sysmon a été installé avec la configuration filtrée SwiftOnSecurity pour éliminer le bruit système légitime.

L'agent Wazuh a ensuite été configuré (configs/ossec-sysmon-snippet.xml) pour collecter le canal Microsoft-Windows-Sysmon/Operational au format eventchannel


## ✅ Validation & Premières alertes observées
1. Enrôlement de l'agent Windows 11
L'agent PC-Windows11 est enregistré auprès du manager local et remonte son statut actif en temps réel dans la console Wazuh :
<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/f4fc1739-0b27-443f-a292-181c13ce58e6" />



2. Ingestion des événements Sysmon & Premier Triage (Faux Positif)
La télémétrie Sysmon remonte dans le module Threat Hunting avec enrichissement automatique MITRE ATT&CK :

<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/c834a2c4-e86a-460d-b87f-0f9cbac51754" />



Observation notable lors du déploiement : L'extraction de l'archive d'installation de Sysmon dans un répertoire temporaire a immédiatement déclenché une alerte native critique de niveau 15 (Rule ID 92213 — Executable file dropped in folder commonly used by malware).

Analyse SOC : Il s'agit d'un faux positif légitime lié à l'action d'administration effectuée sur le poste. Ce comportement illustre l'importance de la phase de tuning (création d'exceptions ciblées sur les chemins ou hashs d'administration légitimes) avant mise en production.

## 📂 Structure du dossier
configs/.wslconfig : Configuration d'allocation mémoire et CPU de WSL2.

configs/ossec-sysmon-snippet.xml : Bloc d'ingestion du canal Sysmon dans l'agent Wazuh.


---
## Dashboards SOC (Wazuh)

Objectif : visualiser les événements d'authentification et de gestion de comptes Windows pour repérer rapidement une activité anormale, puis pivoter vers les logs bruts pour investiguer.

| Dashboard | Ce qu'il détecte | Event IDs | Statut |
|---|---|---|---|
| Failed Windows logon | Échecs d'authentification (brute force, password spraying) | 4625 | Fait |
| Windows account changes over time | Création, suppression de comptes, ajout à un groupe privilégié | 4720, 4726, 4732 | Fait |
| Linux failed SSH authentication | Échecs de connexion SSH | sshd | À faire (agent Linux non déployé) |


Détail de la méthode : voir dashboards.md.

## File Integrity Monitoring (Linux)

Objectif : détecter la création, la modification et la suppression de fichiers dans un répertoire surveillé.

Environnement : agent Wazuh sur Ubuntu (ThinkPad), connexion d'administration en SSH depuis le poste principal.

Configuration : répertoire `/opt/company-data` surveillé via `syscheck` dans l'`ossec.conf` de l'agent mode realtime utilise.

Test : création, modification puis suppression de `/opt/company-data/test.txt`.

Résultat : trois événements distincts remontés dans Wazuh (ajout, modification, suppression), avec chemin, empreintes avant/après et règle associée. 
Detail de la methode : voir detection-guest.md

## 🏗️ Architecture & Flux de logs

L'environnement repose sur une architecture conteneurisée isolée sous WSL2 communiquant avec l'agent déployé sur le système hôte :

```text
+-------------------------------------------------------+
|              Hôte Windows 11 (Endpoint)               |
|                                                       |
|  [ Journaux Windows ] + [ Sysmon (SwiftOnSecurity) ]  |
|                          |                            |
|                          v                            |
|               [ Agent Wazuh v4.9.2 ]                  |
+--------------------------+----------------------------+
                           | TCP/1514 & 1515 (Chiffré)
                           v
+-------------------------------------------------------+
|         Docker Desktop / WSL2 (Single-Node)           |
|                                                       |
|  [ Wazuh Manager ] ---> [ Wazuh Indexer (OpenSearch) ]|
|                                  |                    |
|                                  v                    |
|                         [ Wazuh Dashboard ]           |
|                         (https://localhost)           |
+-------------------------------------------------------+

