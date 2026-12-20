## Dashboard : Failed Windows logon

**Question à laquelle il répond** : y a-t-il des tentatives de connexion échouées anormales, et sur quels comptes ?

**Source des données** : journal Windows Security collecté par l'agent Wazuh, index `wazuh-alerts-*`.

**Filtre principal** : `data.win.system.eventID: 4625` (attention à la casse exacte du champ).

**Champs exploités** :
- `data.win.eventdata.targetUserName` : compte ciblé
- `data.win.eventdata.logonType` : type de connexion (2 interactif, 3 réseau...)
- `data.win.eventdata.subStatus` : distingue compte inexistant (`0xC0000064`) et mauvais mot de passe (`0xC000006A`)

**Génération de l'activité de test** : j'ai tente de me connecter à mon compte utilisateur avec plusieurs mauvais mot de passe

**Lecture / interprétation** : Il a eu 3 tentatives ratées à 2026-12-20T11:12:19.869Z

**Pistes d'investigation** : vérifier l'IP source, regarder si un `4624` suit les échecs (compte possiblement compromis), comparer avec l'activité habituelle.

**Limites** : un échec isolé est normal (faute de frappe). Un seuil et une corrélation seront nécessaires pour en faire une alerte .

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/f721893a-5da6-488d-b3ea-f11703bfb25a" />
