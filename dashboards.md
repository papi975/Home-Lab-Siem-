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

## Dashboard : Windows account changes over time

**Question à laquelle il répond** : des comptes sont-ils créés, supprimés ou élevés en privilèges, et à quel moment ?

**Filtre** : `data.win.system.eventID` parmi `4720`, `4726`, `4732`.

**Visualisation** : histogramme par date, réparti par `data.win.system.eventID`.

**Génération de l'activité de test** : [créer un compte local de test, l'ajouter au groupe Administrateurs, puis le supprimer].

**Lecture / interprétation**

Séquence de test jouée avec `net user` et `net localgroup` : création d'un compte local, ajout au groupe Administrateurs, retrait, suppression. Les événements 4720, 4732, 4733 et 4726 sont visibles dans l'Observateur d'événements Windows puis dans Wazuh (Discover et dashboard).

Prérequis découvert : les sous-catégories d'audit « User Account Management » et « Security Group Management » étaient désactivées par défaut. Sans elles, aucun de ces événements n'est généré. Elles ont été activées avec `auditpol`.

Points d'analyse :
- Dans 4720 et 4726, `targetUserName` désigne le compte créé ou supprimé. Dans 4732 et 4733, il désigne le groupe concerné. Le sens du champ change donc selon l'événement.
- `subjectUserName` identifie le compte qui a exécuté l'action. Pour un compte local, `subjectDomainName` contient le nom de la machine.
- Lors de la création d'un compte local, Windows l'ajoute automatiquement au groupe Utilisateurs, ce qui produit un 4732 légitime. Un détecteur doit donc cibler le groupe Administrateurs (SID de groupe S-1-5-32-544) et non tous les 4732.

**Limites** : sur un poste personnel, ces événements sont rares, donc le dashboard est surtout démonstratif. En entreprise, il faudrait croiser avec les demandes légitimes de l'administration.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/813dca9d-856f-4edd-890d-437a5172fbdd" />

- Le SID d'un compte (S-1-5-21-...) se termine par un RID. À partir de 1000, ce sont des comptes créés par un utilisateur. Le RID identifie le compte, pas ses privilèges.

Hypothèse d'investigation en contexte réel : un 4720 suivi peu après d'un 4732 sur le groupe Administrateurs, effectué par un compte inhabituel ou en dehors des heures ouvrées, évoque une persistance (MITRE ATT&CK T1136 et T1098).
