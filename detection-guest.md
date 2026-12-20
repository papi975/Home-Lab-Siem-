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
