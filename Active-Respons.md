##  Active Response (`firewall-drop`)

### Chaîne observée
1. Échecs SSH (règle native) 
2. Corrélation 100101 
3. Exécution de `firewall-drop` sur l'agent 
4. Alerte 651 (Host Blocked) 
5. Levée du blocage après le `timeout` : alerte 652 (Host Unblocked)

### Mesures (heure affichée par Wazuh)
| Événement | Heure | Délai |
|---|---|---|
| Alerte 100101 | 23:32:06 | |
| Alerte 651 (blocage) | 23:32:08 | ≈ 2 s après la corrélation |
| Alerte 652 (déblocage) | 23:42:08 | ≈ 10 min de blocage |

Le champ `data.srcip` est identique sur les alertes 100101 et 651 (172.20.192.1).

### Limites constatées
- **IP source masquée par la traduction d'adresse** : l'agent voit 172.20.192.1, la passerelle virtuelle WSL (Windows du ThinkPad), et jamais l'IP du PC d'origine. L'Active Response a bloqué l'IP vue par l'agent, pas l'attaquant réel. Le blocage affecte tout le trafic relayé par cette passerelle.


### Risques d'une réponse automatique en production
- Faux positif : un utilisateur légitime qui se trompe trois fois est bloqué.
- Usurpation d'IP : un attaquant peut provoquer le blocage d'une adresse légitime.
- Auto-blocage de l'administrateur : prévoir une liste blanche et un `timeout` court.
- Intermédiaire réseau (NAT, proxy, relais) : l'IP bloquée peut être celle de l'équipement et non de l'attaquant.

### Pistes d'amélioration
- Mode réseau `mirrored` de WSL, ou agent sur une machine en réseau ponté, pour conserver l'IP source réelle.
- Alerte à valider par un analyste plutôt que blocage automatique, ou Active Response limité aux cas à forte confiance.


<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/fabe5a0f-9541-42a5-b375-645147a89566" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/05aed776-3577-4449-8acd-fd2281a4117a" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/40a893a1-8f32-41df-b300-de3b3ee99dbc" />
