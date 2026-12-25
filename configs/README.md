# Configurations publiées

- [WSL2](wsl/.wslconfig) : paramètres du laboratoire.
- [Collecte Sysmon](wazuh/agent/sysmon-eventchannel.xml) : fragment à intégrer à la configuration de l'agent Windows, pas un fichier `ossec.conf` complet.
- [FIM Linux](wazuh/agent/fim-linux.xml) : extrait relevé dans le bloc `syscheck` de la configuration réelle de l'agent Linux ; ne pas remplacer le fichier complet.
- [Commande Active Response `firewall-drop`](wazuh/manager/firewall-drop-command.xml) : déclaration réellement retrouvée sur le Manager ; ne configure pas à elle seule une réponse automatique.
- [Dashboard Basic SOC overview (NDJSON)](wazuh/dashboards/basic-soc-overview.ndjson) : export des quatre objets sauvegardés et de leurs références, sans données d'alertes brutes.
- [Règle 100100](wazuh/rules/100100-guest-enabled.xml) et [règle 100101](wazuh/rules/100101-ssh-auth-failures.xml) : transcriptions des règles visibles dans les captures du dépôt d'origine.

Les XML sont des fragments documentaires pour le laboratoire. Avant de les intégrer, vérifier la version Wazuh, les identifiants de règles existants et la configuration active. La syntaxe XML peut être contrôlée indépendamment ; la validité opérationnelle doit être testée sur le Wazuh Manager (les règles parentes et les événements de test sont nécessaires).

Les configurations Docker Compose, le bloc d'activation historique d'Active Response, et le profil Sysmon exact ne sont pas disponibles ici.
