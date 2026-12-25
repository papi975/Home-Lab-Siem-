# SOC Home Lab — Wazuh & Sysmon

**Projet personnel de cybersécurité défensive · Windows 11 / Linux · Wazuh 4.9.2**

Déploiement d’un mini-SOC sur deux machines personnelles pour collecter des événements de sécurité, concevoir et valider des détections, analyser les alertes et expérimenter une réponse automatisée. Le laboratoire est un environnement d’apprentissage contrôlé, pas une infrastructure de production.

Inspiré du **Wazuh SOC Analyst Challenge** de MyDFIR, le projet a été adapté à mon matériel et à Windows 11. J’ai notamment configuré la collecte Sysmon, développé deux règles personnalisées, testé leur comportement et analysé les limites dues au réseau WSL2.

## Résultats documentés

| Cas d’usage | Résultat observé | Documentation |
|---|---|---|
| Collecte Windows | Agent Windows 11 enrôlé ; événements Sysmon collectés | [Architecture et collecte](docs/architecture-collecte.md) |
| Triage Sysmon | Alerte native 92213 (niveau 15) expliquée par l’extraction de Sysmon | [Analyse de l’alerte](docs/architecture-collecte.md#triage-de-lalerte-92213) |
| Authentification Windows | Échecs 4625 visualisés dans Wazuh | [Dashboards](docs/dashboards.md) |
| Gestion des comptes Windows | Création, modification de groupe et suppression observées | [Dashboards](docs/dashboards.md) |
| Intégrité de fichiers Linux | Modification (550) et suppression (553) confirmées en temps réel | [FIM Linux](docs/fim-linux.md) |
| Activation du compte Invité | Règle 100100, test positif et négatif | [Détection Windows](docs/detection-guest.md) |
| Échecs SSH répétés | Règle 100101, seuil atteint au troisième échec selon le test | [Détection SSH](docs/detection-ssh.md) |
| Active Response (test historique) | Blocage observé après ~2 s ; levée après ~10 min ; limite NAT identifiée | [Analyse de la réponse](docs/active-response.md) |

## Architecture

```mermaid
flowchart LR
    subgraph PC["PC principal — Windows 11 (16 Go)"]
        W["Agent Wazuh + Sysmon"]
        subgraph Docker["Docker Desktop / WSL2 (single-node)"]
            M["Wazuh Manager"]
            I["Wazuh Indexer"]
            D["Wazuh Dashboard"]
            M --> I --> D
        end
        W -->|Événements Windows| M
    end
    subgraph TP["ThinkPad — Windows + WSL2"]
        L["Agent Wazuh — Ubuntu"]
    end
    L -->|Événements Linux / SSH / FIM| M
    M -.->|Active Response testée : firewall-drop| L
```

[Architecture, contraintes et collecte](docs/architecture-collecte.md) · [Paramètres WSL2](configs/wsl/.wslconfig)

## Détections personnalisées

| ID | Signal | Niveau | ATT&CK (contexte) | Configuration |
|---|---|---:|---|---|
| 100100 | Événement 4722 et SID cible se terminant par `-501` | 12 | T1078.001 | [XML](configs/wazuh/rules/100100-guest-enabled.xml) |
| 100101 | Échecs SSH corrélés par IP source, fenêtre de 120 s | 10 | T1110.001 | [XML](configs/wazuh/rules/100101-ssh-auth-failures.xml) |

Le déclenchement d'une règle ne suffit pas à démontrer une compromission. Le contexte, les tests négatifs et les possibilités de faux positifs font partie de l'analyse.

## Démarche SOC

1. Collecter et vérifier la présence de télémétrie pertinente.
2. Formuler une hypothèse et identifier les champs utiles.
3. Développer une règle ou une visualisation.
4. Générer une activité de test autorisée puis vérifier le résultat.
5. Interpréter le signal et documenter les limites ou les actions recommandées.

Le cas Active Response met en évidence une limite importante : derrière le NAT de WSL2, une réponse automatique peut bloquer la passerelle virtuelle plutôt que la véritable source. Voir [le retour d’expérience](docs/active-response.md).

## Reproductibilité et état du projet

Les deux règles XML ont été retranscrites à partir des captures originales. Le [snippet Sysmon](configs/wazuh/agent/sysmon-eventchannel.xml) et le [dimensionnement WSL](configs/wsl/.wslconfig) sont les configurations initialement publiées. Les résultats décrivent les tests réalisés dans le laboratoire ; ils ne constituent pas une nouvelle campagne de tests.

À compléter :
- [x] Publier le [fragment FIM réellement utilisé](configs/wazuh/agent/fim-linux.xml).
- [x] Publier la [déclaration `firewall-drop` retrouvée](configs/wazuh/manager/firewall-drop-command.xml) et documenter l'écart avec le test historique.
- [x] Publier le [dashboard réimportable et ses visualisations](configs/wazuh/dashboards/basic-soc-overview.ndjson).
- [ ] Exporter des événements d'exemple anonymisés.
- [ ] Tester le non-déclenchement de la corrélation SSH sous le seuil et avec des IP distinctes.
- [ ] Vérifier et documenter une exception ciblée pour l’alerte 92213.
- [ ] Tester une architecture réseau permettant d’identifier la source réelle.

## Références

- [Documentation Wazuh](https://documentation.wazuh.com/)
- [Sysmon — Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Configuration Sysmon SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config)
- [MITRE ATT&CK — Default Accounts](https://attack.mitre.org/techniques/T1078/001/)
- [MITRE ATT&CK — Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
