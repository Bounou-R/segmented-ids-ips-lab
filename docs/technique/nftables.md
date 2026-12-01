# NFT

## Description

nft est l'outil en ligne de commande utilisé pour configurer, gérer et vérifier les règles de filtrage et de classification des paquets dans le noyau Linux, au sein du framework nftables. Le sous-système du noyau Linux est appelé nf_tables, et « nf » signifie Netfilter.
(Source : netfilter.org)

Au sein du projet, nft permettra de :

- Contrôler les communications entre le LAN, la DMZ et EXT

- Protéger les services hébergés sur le routeur

- Effectuer le NAT sortant vers Internet

- Journaliser les paquets refusés

- Bloquer dynamiquement certaines adresses IP



| Hook | Fonction |
| :--- | :--- |
| **INPUT** | Paquets destinés à la machine locale |
| **OUTPUT** | Paquets générés par la machine locale |
| **FORWARD** | Paquets transférés vers une autre machine |


INPUT: Chaine qui examine les paquets entrants destinés à un service du routeur

OUTPUT : Chaîne qui examine les paquets générés par les processus du routeur

FORWARD: Chaîne qui examine les paquets qui traversent le routeur pour rejoindre une autre machine
