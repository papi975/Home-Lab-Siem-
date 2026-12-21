## Détection : activation du compte Invité (Event ID 4722)

**Objectif** : être alerté quand le compte Invité Windows est activé.

**Requête retenue** :
`data.win.system.eventID: 4722 AND data.win.eventdata.targetSid: *-501`

**Pourquoi le SID et non le nom** : le compte Invité intégré a toujours le RID 501, quelle que soit la langue du système, alors que son nom peut être modifié.

**Validation** :
- Test négatif : activation du compte `labtest` (RID 1004) → événement 4722 visible, mais absent de la requête sur `-501`.
- Test positif : activation du compte Invité → événement présent dans la requête.

**Limite** : cette requête détecte l'activation, pas un Guest déjà actif avant la mise en place de la surveillance.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e84beebb-5c17-424e-951c-9488f74186dd" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0085e804-4b66-4ef9-9cc7-3f23a84687e9" />


### 5.2 Regle 100100 : compte Invité activé (100100)

**Détection** : événement Windows 4722 (compte activé) dont le SID de la cible se termine par -501 (compte Invité intégré).

**Choix de conception** : détection sur le RID 501 plutôt que sur le nom, car le nom dépend de la langue et peut être modifié.

**Règle parente** : règle native de Wazuh sur les comptes activés ou créés (la règle 100100 la spécialise via `if_sid`).

**Niveau** : 12. Activer le compte Invité est rare et suspect en environnement normal.

**Validation** : test positif (activation du Guest : alerte 100100) et test négatif (activation de `labtest` : pas d'alerte 100100).

**MITRE ATT&CK** : T1078.001 (Valid Accounts : Default Accounts).

**Limites** : détecte l'activation, pas un Guest déjà actif avant la surveillance. Risque de faux positif sur un poste où l'administrateur l'active volontairement.

<img width="745" height="317" alt="image" src="https://github.com/user-attachments/assets/099ee49b-c015-4fe7-895a-f2d2a0b6d72a" />


### 5.3 Règle 100101 : 3 échecs SSH depuis la même IP en 120 s
- Corrélation d'événements « sshd: authentication failed » avec `frequency="3"`, `timeframe="120"` et `same_source_ip`.
- Niveau 10, MITRE ATT&CK T1110.001 (Brute Force : Password Guessing).
- Validation : la règle se déclenche dès la 3e tentative.

<img width="926" height="270" alt="image" src="https://github.com/user-attachments/assets/deeb1881-f63a-467d-b380-81242fcc62e5" />


