# Détection Windows — activation du compte Invité

**Objectif :** repérer l'activation du compte Invité intégré, indépendamment de la langue ou d'un éventuel renommage.

| Paramètre | Valeur |
|---|---|
| Règle | 100100 |
| Niveau | 12 |
| Parent | 60109 |
| Événement Windows | 4722 (compte activé) |
| SID cible | se termine par `-501` |
| ATT&CK | T1078.001 (Default Accounts), contexte indicatif |

[Règle XML retranscrite depuis la capture originale](../configs/wazuh/rules/100100-guest-enabled.xml)

## Hypothèse et recherche

Le RID 501 désigne le compte Invité intégré. Le SID est donc plus robuste que son nom d'affichage.

```text
data.win.system.eventID: 4722 AND data.win.eventdata.targetSid: *-501
```

## Validation effectuée

| Cas | Résultat attendu | Résultat observé |
|---|---|---|
| Activation du compte de test `labtest` (RID 1004) | Événement 4722, sans alerte 100100 | Conforme |
| Activation du compte Invité | Événement 4722 et alerte 100100 | Conforme |

## Preuves du test positif — 20 décembre 2026

Les deux vues de la même alerte, horodatée **21:43:04.111** (heure affichée par le Dashboard), montrent l'événement Windows et la règle Wazuh déclenchée. L'heure de l'événement Windows était 20:43:03.0998372 UTC.

![Événement Windows 4722 : compte Invité et RID 501](evidence/guest-activated-event-redacted.png)

*Capture 1 — journal Security, événement 4722, compte cible Invité et suffixe du SID -501.*

![Alerte Wazuh 100100 de niveau 12, MITRE T1078.001](evidence/guest-activated-rule-redacted.png)

*Capture 2 — règle 100100, niveau 12 et classification MITRE ATT&CK T1078.001. L'horodatage correspond à celui de la capture 1.*

Les images sont des captures originales recadrées. Les identifiants locaux (IP, domaine, utilisateur, identifiant de session et préfixes des SID) ont été occultés à l'aide de rectangles opaques ; les champs techniques visibles n'ont pas été modifiés.

Le test négatif a été décrit dans le journal de laboratoire. Pour obtenir une preuve visuelle complémentaire, il reste à afficher la requête sur le compte de contrôle et celle sur la règle 100100 pendant une même fenêtre de test.

## Triage et limites

- Identifier le compte ayant exécuté l'action, la machine et le contexte d'administration.
- Vérifier si l'activation était autorisée et si des connexions à ce compte suivent l'événement.
- Une activation n'est pas en elle-même une preuve d'utilisation malveillante de comptes par défaut.
- Un compte Invité déjà actif avant la collecte n'est pas détecté par cette règle ; une activation légitime peut être alertée.
