# 🛡️ Home-Lab SIEM : Wazuh & Sysmon

Mini-SOC local pour collecter la télémétrie d’un poste Windows 11 et d’un agent Linux, créer des détections et les tester. Projet inspiré de la série MyDFIR (Wazuh SOC Analyst Challenge), adaptée à Windows 11.

## ✅ Réalisations
| Sujet | Résultat | Détail |
|---|---|---|
| Collecte Windows | Agent Wazuh + Sysmon (profil SwiftOnSecurity) | ci-dessous |
| Dashboards | Échecs de connexion, changements de comptes | [dashboards.md](dashboards.md) |
| FIM Linux | Ajout, modification et suppression détectés | ci-dessous |
| Règle 100100 | Activation du compte Invité (4722, RID 501), T1078.001 | [detection-guest.md](detection-guest.md) |
| Règle 100101 | 3 échecs SSH, même IP, 120 s, T1110.001 | [detection-guest.md](detection-guest.md) |
| Active Response | Blocage `firewall-drop` d’environ 10 min | [Active-Response.md](Active-Response.md) |

## 🏗️ Architecture
```text
PC principal (Windows 11, 16 Go)          ThinkPad (Windows + WSL2)
├─ Agent Wazuh + Sysmon ──┐               └─ Ubuntu : agent Wazuh
│                         ▼                              │
└─ Docker Desktop / WSL2 : Manager ◄─────────────────────┘
                           └─► Indexer ─► Dashboard
```

## ⚙️ Stack et dimensionnement
- Wazuh 4.9.2 en single-node (Docker Compose).
- WSL2 limité à 6 Go de RAM et 4 processeurs ([.wslconfig](Configs/.wslconfig)).
- `vm.max_map_count=262144` pour l’indexer.
- Collecte du canal `Microsoft-Windows-Sysmon/Operational` ([snippet](ossec-sysmon-snippet.xml)).

## 🔍 Premiers résultats
Agent `PC-Windows11` enrôlé et actif :

<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/f4fc1739-0b27-443f-a292-181c13ce58e6" />

**Premier triage :** l’extraction de l’archive Sysmon a déclenché la règle `92213` (niveau 15, exécutable déposé dans un dossier souvent utilisé par des malwares). J’ai conclu à un faux positif, lié à ma propre action d’administration. Une exception ciblée reste à mettre en place.

<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/c834a2c4-e86a-460d-b87f-0f9cbac51754" />

## 📁 File Integrity Monitoring (Linux)
Le répertoire `/opt/company-data` est surveillé par `syscheck` en mode temps réel. La création, la modification puis la suppression de `test.txt` ont produit trois événements distincts dans Wazuh.

## 🚧 À faire
- Publier les règles personnalisées et les configurations FIM et Active Response.
- Créer le dashboard des échecs SSH Linux.
- Appliquer le tuning de l’alerte `92213`.
