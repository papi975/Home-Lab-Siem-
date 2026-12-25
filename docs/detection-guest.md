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

## Triage et limites

- Identifier le compte ayant exécuté l'action, la machine et le contexte d'administration.
- Vérifier si l'activation était autorisée et si des connexions à ce compte suivent l'événement.
- Une activation n'est pas en elle-même une preuve d'utilisation malveillante de comptes par défaut.
- Un compte Invité déjà actif avant la collecte n'est pas détecté par cette règle ; une activation légitime peut être alertée.
