# Détection Linux — échecs SSH répétés

**Objectif :** repérer une série d'échecs d'authentification SSH depuis une même adresse source.

| Paramètre | Valeur |
|---|---|
| Règle | 100101 |
| Niveau | 10 |
| Événement parent corrélé | 5760 |
| Fréquence configurée | 3 |
| Fenêtre configurée | 120 secondes |
| Clé de corrélation | IP source |
| ATT&CK | T1110.001 (Password Guessing) |

[Règle XML retranscrite depuis la capture originale](../configs/wazuh/rules/100101-ssh-auth-failures.xml)

## Validation effectuée

Le test en laboratoire a déclenché la règle au troisième échec constaté. Le journal d'alerte montrait les échecs d'authentification et l'adresse source vue par l'agent.

### Preuve d'alerte — 21 décembre 2026

![Alerte SSH Wazuh 100101, niveau 10, fréquence 3 et T1110.001](evidence/ssh-detection-100101.png)

*Capture originale recadrée : l'alerte 100101 est horodatée à 23:32:06.937 (heure affichée), avec le niveau 10 et la fréquence 3. Les identifiants locaux et le journal brut ont été exclus du cadrage. La correspondance avec MITRE ATT&CK est un contexte de détection, non une certitude de compromission.*

## Triage et limites

Une série d'échecs est un signal à investiguer, pas une preuve d'attaque. Vérifier le compte ciblé, l'origine des échecs, un éventuel succès ultérieur, la répétition et le contexte d'utilisation.

Dans le laboratoire, le NAT WSL2 fait apparaître la passerelle virtuelle comme source. Une corrélation par IP peut donc regrouper plusieurs clients derrière la même passerelle.

## Validation à compléter

- Tester deux échecs et vérifier l'absence de déclenchement de la règle personnalisée.
- Tester des échecs provenant de sources distinctes et vérifier l'isolation des corrélations.
- Tester des événements séparés par un délai supérieur à la fenêtre et documenter le résultat.

Voir [Active Response](active-response.md) pour le test de blocage et sa limite réseau.
