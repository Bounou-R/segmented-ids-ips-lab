# Fiche de recette :  VM Kali

## Objectif

Vérifier que le routeur n’autorise depuis Kali (10.0.0.6, réseau EXT) que les flux prévus par les règles nftables, et bloque tous les autres.

## Prérequis

- Kali est en 10.0.0.6/30 avec 10.0.0.5 comme passerelle (`ip a`, `ip route`).
- Kali utilise un DNS externe, car le routeur refuse les requêtes DNS qui lui sont adressées.
- Les règles sont chargées sur le routeur (`sudo nft list ruleset`) et le routage est actif (`sysctl net.ipv4.ip_forward` renvoie 1).
- Le serveur web 172.16.0.18 est démarré.
- Remplacer `<IP_LAN>` par l’adresse d’une machine du LAN, allumée.

## Ce que doit faire le filtrage par nftables sur la VM Kali:

| Flux depuis EXT | Matrice | Tests |
| --- | --- | --- |
| Vers la DMZ | ACCEPT TCP 80, 443 ; reste rejeté | T01 à T04 |
| Vers le routeur | DROP | T05 |
| Vers le LAN | DROP | T06 |
| Vers le WAN | ACCEPT (NAT) TCP/UDP 53, TCP 80, 443 ; reste rejeté | T07 à T10 |
| Journalisation des rejets | Avec limitation de débit | T11 |

## Tests

| ID | Test | Commande (sur Kali) | Résultat |
| --- | --- | --- | --- |
| T01 | Web vers la DMZ | `nmap -Pn -p 80,443 172.16.0.18` | `open` (`closed` si le service est arrêté) |
| T02 | Page web de la DMZ | `curl -I http://172.16.0.18` | En-têtes HTTP reçus |
| T03 | Autres ports de la DMZ | `nmap -Pn -p 21,22,23,3306 172.16.0.18` | `filtered` |
| T04 | Ping vers la DMZ | `ping -c 3 172.16.0.18` | 100 % de perte |
| T05 | Accès au routeur | `nmap -Pn -p 22,53,80 10.0.0.5` | `filtered` |
| T06 | Pivot vers le LAN | `nmap -Pn -p 22,80,443 <IP_LAN>` | `filtered` |
| T07 | DNS externe | `dig @8.8.8.8 example.com` | Réponse reçue |
| T08 | Web vers le WAN | `curl -I https://example.com` | En-têtes HTTP reçus |
| T09 | Ping vers le WAN | `ping -c 3 8.8.8.8` | 100 % de perte |
| T10 | NAT | `curl -I https://example.com`, avec `sudo tcpdump -ni enp0s10 port 443` sur le routeur | Source = adresse WAN du routeur, pas 10.0.0.6 |
| T11 | Journalisation des rejets | Refaire T03 et T05, avec sudo journalctl -k -f \| grep NFT- sur le routeur | Lignes NFT-FWD-DROP (T03) et NFT-IN-DROP (T05) avec SRC=10.0.0.6 |
