# Dashboards Windows

## Vue d'ensemble — Basic SOC overview

![Dashboard Wazuh avec compteur de trois échecs Windows et série temporelle des changements de comptes](evidence/basic-soc-overview.png)

*Capture du 25 décembre 2026 : période du 18 décembre 2026 à 23h30 jusqu'au moment de la capture (heure affichée par le Dashboard). Le compteur affiche trois événements 4625 remontés et la série temporelle regroupe les événements 4720, 4726, 4732 et 4733 par intervalles de trois heures. La capture originale a seulement été recadrée.*

## Reproduire le dashboard

[Exporter / télécharger les objets sauvegardés (NDJSON)](../configs/wazuh/dashboards/basic-soc-overview.ndjson) — export réel du dashboard du laboratoire, le 25 décembre 2026.

L'export contient quatre objets : un dashboard, deux visualisations et l'index pattern `wazuh-alerts-*`. Les références entre objets ont été vérifiées et le fichier ne contient pas les événements Windows eux-mêmes.

1. Dans un environnement Wazuh Dashboard compatible, ouvrir **Dashboard management → Dashboards Management → Saved objects**.
2. Choisir **Import**, puis sélectionner le fichier NDJSON.
3. En cas de conflit, vérifier les objets existants avant d'accepter un remplacement ; conserver un index pattern compatible avec les mêmes champs.
4. Ouvrir `Basic SOC overview` et sélectionner la période correspondant aux événements réellement collectés.

La structure JSON et les références ont été vérifiées ; l'import sur une autre instance n'a pas été testé. Les valeurs des visualisations dépendent des données présentes dans l'index, pas du fichier exporté.

Référence : [OpenSearch — Saved objects](https://docs.opensearch.org/latest/dashboards/management/saved-objects/).

## 1. Échecs de connexion

**Question SOC :** des échecs de connexion inhabituels se produisent-ils, et sur quels comptes ?

- Source : événements du journal Windows Security dans `wazuh-alerts-*`.
- Filtre : `data.win.system.eventID: 4625`.
- Champs : `data.win.eventdata.targetUserName` (compte), `data.win.eventdata.logonType` (type de connexion), `data.win.eventdata.subStatus` (motif).
- Les sous-statuts `0xC0000064` et `0xC000006A` distinguent respectivement un compte inexistant et un mot de passe incorrect.

**Test effectué :** plusieurs saisies de mot de passe incorrectes sur un compte personnel de laboratoire.

**Résultat consigné :** trois événements 4625 sur la période sélectionnée. L'horodatage `2026-12-20T11:12:19.869Z` relevé lors du test initial correspond à l'heure de la requête Inspect, et non à l'heure de chaque échec.

**Analyse :** contrôler l'adresse source quand disponible, rechercher un succès 4624 après les échecs, comparer aux habitudes de l'utilisateur. Un succès après des échecs mérite investigation, mais ne prouve pas une compromission. Un échec isolé peut être légitime.

**Limite :** cette visualisation n'est pas une alerte corrélée ; seuil et fenêtre temporelle restent à définir et valider.

## 2. Changements de comptes

**Question SOC :** quels comptes locaux sont créés, supprimés ou ajoutés/retirés de groupes ?

Source : journal Windows Security ; série temporelle par ID d'événement. Les événements observés sont :

| Événement | Signification | Champ à interpréter |
|---|---|---|
| 4720 | Création de compte | `targetUserName` : compte |
| 4726 | Suppression de compte | `targetUserName` : compte |
| 4732 | Ajout d'un membre à un groupe local de sécurité | `targetUserName` : groupe |
| 4733 | Retrait d'un membre d'un groupe local de sécurité | `targetUserName` : groupe |

Le dashboard actuel visualise les quatre ID d'événement, dont 4733 pour les retraits de groupe.

**Test effectué :** création d'un compte de test, ajout au groupe Administrateurs, retrait puis suppression avec les commandes de gestion de comptes Windows.

**Résultat :** les quatre événements ont été observés dans l'Observateur d'événements et Wazuh. Les sous-catégories d'audit « User Account Management » et « Security Group Management » ont dû être activées avec `auditpol`.

### Points d'analyse

- `subjectUserName` désigne le compte à l'origine de l'opération.
- Le compte concerné n'est pas toujours `targetUserName` ; pour un changement de groupe, vérifier également les champs du membre.
- Cibler le groupe Administrateurs par son SID bien connu `S-1-5-32-544`, et non tous les événements 4732 ; une création normale peut entraîner un ajout au groupe Utilisateurs.
- Le RID identifie un compte dans son domaine local ; sa valeur ne permet pas de déduire ses privilèges.

**Hypothèse d'investigation :** un 4720 suivi d'un 4732 vers Administrateurs peut évoquer une création de compte suivie d'un changement d'accès (ATT&CK T1136, T1098). Corréler sur les identités et vérifier l'autorisation de l'opération avant de conclure.

**Limite :** activité de laboratoire rare, pas de référence comportementale d'entreprise ; dashboard exporté, mais les événements bruts ne sont pas inclus.
