# Retour d'expérience — Active Response

## Objectif

Évaluer le comportement d'une réponse automatisée après la corrélation d'échecs SSH dans le laboratoire.

## Configuration retrouvée — 25 décembre 2026

La commande `firewall-drop` est déclarée dans le fichier `/var/ossec/etc/ossec.conf` du Wazuh Manager, dans le conteneur Docker `single-node-wazuh.manager-1`. Voir le [fragment XML réellement relevé](../configs/wazuh/manager/firewall-drop-command.xml).

- `name` et `executable` identifient la commande.
- `timeout_allowed` autorise l'utilisation d'une expiration. Ce paramètre ne définit pas lui-même la durée.

Lors de la vérification, seul un exemple commenté de bloc `<active-response>` a été trouvé dans le fichier inspecté. La configuration d'activation utilisée le 21 décembre (association avec la règle 100101, emplacement et valeur exacte du timeout) n'a donc pas été retrouvée. Les dix minutes correspondent à un délai observé entre événements, pas à une valeur de configuration relue.

**Décision :** conserver les observations historiques sans réactiver automatiquement le blocage dans cette architecture NAT. La déclaration d'une commande n'est pas une preuve qu'une réponse est actuellement active.

## Chaîne observée le 21 décembre 2026

1. Échecs SSH (règle native).
2. Corrélation par [la règle 100101](detection-ssh.md).
3. Exécution de `firewall-drop` sur l'agent.
4. Alerte 651 : hôte bloqué.
5. Alerte 652 : hôte débloqué après expiration du délai.

## Chronologie

Heures affichées dans Wazuh lors de l'expérience ; les délais sont calculés à partir de ces heures.

| Événement | Heure | Délai |
|---|---|---|
| 100101 — Corrélation | 23:32:06.937 | Départ |
| 651 — Blocage | 23:32:08.945 | ~2 s après la corrélation |
| 652 — Déblocage | 23:42:08.265 | ~10 min après le blocage |

La même valeur de `data.srcip` a été observée sur les alertes 100101 et 651. L'adresse locale et les identifiants personnels ne sont pas repris ici.

### Preuves de blocage et de levée du blocage

![Wazuh 651 — blocage par firewall-drop Active Response](evidence/active-response-blocked-651.png)

*Capture 1 — événement 651 à 23:32:08.945, environ 2 secondes après la [corrélation SSH](detection-ssh.md).*

![Wazuh 652 — levée du blocage par firewall-drop Active Response](evidence/active-response-unblocked-652.png)

*Capture 2 — événement 652 à 23:42:08.265, environ 10 minutes après le blocage.*

Les deux captures originales ont été recadrées pour exclure les données locales identifiantes et le journal brut. Les valeurs techniques visibles n'ont pas été modifiées.

## Conclusion

Le mécanisme de réponse a produit les alertes de blocage et de levée du blocage attendues. **Le résultat ne démontre pas un blocage fiable du véritable attaquant** : le NAT de WSL2 masque l'adresse du poste d'origine. Le composant bloqué était la passerelle virtuelle vue par l'agent, ce qui peut affecter d'autres flux relayés.

## Risques et recommandations

| Risque | Mesure proposée, non encore validée |
|---|---|
| Erreurs légitimes répétées | Valider le contexte ou adapter le seuil selon l'environnement |
| Auto-blocage d'administration | Exclusions justifiées, délai limité, procédure de récupération |
| Source masquée par NAT/proxy | Mesurer la visibilité réelle de l'IP avant d'automatiser le blocage |
| Attribution incertaine | Préférer une alerte avec validation humaine à une réponse automatique à faible confiance |

Une VM en réseau ponté ou un mode réseau WSL adapté pourrait améliorer la visibilité, mais le résultat reste à vérifier. Le bloc d'activation historique reste indisponible ; une nouvelle configuration devrait être validée dans un laboratoire contrôlé avant activation.
