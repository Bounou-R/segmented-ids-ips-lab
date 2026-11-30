# segmented-ids-ips-lab

Projet de mise en place d'un laboratoire réseau segmenté avec détection et
prévention d'intrusion (IDS/IPS).

## Architecture

Le laboratoire organise les équipements autour de trois zones réseau :

- **LAN** : réseau des clients internes ;
- **DMZ** : réseau des services exposés, dont le serveur web ;
- **EXT** : réseau externe utilisé pour les scénarios de validation.

Le routeur assure le filtrage et les services DHCP/DNS. Suricata observe le
trafic en mode IDS ou IPS. Les configurations, règles, scénarios de test et
documents du projet sont classés dans les répertoires dédiés ci-dessous.

## Membres
- Deschamps Vincent
- Vidard Gwenaël
- Bhati Lokendra Singh
- Didier Jules
- Bounou Reyane

## Jalons

État des jalons : à renseigner.

## Arborescence

- `docs/planning/` : répartition des tâches, estimations et planning ;
- `docs/architecture/` : plan d'adressage, matrice de flux et schémas réseau ;
- `docs/recettes/` : fiches de recette et tests de validation ;
- `docs/rapport/` : documentation technique et rapport final ;
- `infra/router/` : configurations nftables et dnsmasq ;
- `infra/server-dmz/` : serveur web, application vulnérable et durcissement SSH ;
- `infra/client-lan/` : scripts et notes de configuration du client ;
- `suricata/config/` : configurations IDS et IPS/nfqueue ;
- `suricata/rules/` : règles personnalisées et sélection Emerging Threats ;
- `suricata/scripts/` : analyse des événements et des journaux ;
- `tests/scenarios-attaques/` : scénarios depuis EXT, DMZ et LAN.
