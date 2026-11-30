# Plan d'adressage IPv4 et matrice de flux

## Plan d'adressage IPv4

* Nécessité d'obtenir 120 hôtes disponibles minimum
* Marge d'évolution à prendre en compte
* Masque choisi donc `/24` pour 256 hôtes (253 en prenant en compte adresse réseau, passerelle et broadcast)
* Formule = $2^{32-24} = 256$

### Adresse réseau LAN
* `192.168.0.0/24` adresse IP réseau
* `192.168.0.1` pour adresse passerelle
* `192.168.0.255` pour broadcast

### Adresse réseau DMZ
* `172.16.0.16/29` adresse IP réseau
* `172.16.0.17` pour adresse passerelle
* `172.16.0.23` pour broadcast

### Adresse zone EXT
* `10.0.0.4/30` adresse IP réseau
* `10.0.0.5` pour adresse passerelle
* `10.0.0.7` pour broadcast

---

## Matrice de flux (Default Deny)

### Zone LAN
* Vers la DMZ (`172.16.0.16/29`) : **TCP 80 / 443** (HTTP/HTTPS)
* Vers EXT / Internet (`10.0.0.4/30` et sortie NAT) : **TCP/UDP 53** (DNS) et **TCP 80 / 443** (HTTP/HTTPS)
* Vers le Routeur (`192.168.0.1`) : **TCP 22** (SSH pour l'administration), **TCP/UDP 53** (DNS) et **UDP 67/68** (DHCP)
* Le reste : **DROP**

### Zone DMZ
* Vers EXT / Internet (`10.0.0.4/30` et sortie NAT) : **TCP/UDP 53** (DNS) et **TCP 80 / 443** (HTTP/HTTPS)
* Vers le Routeur (`172.16.0.17`) : **TCP/UDP 53** (DNS)
* Vers le LAN (`192.168.0.0/24`) : **DROP**
* Le reste : **DROP**

### Zone EXT
* Vers la DMZ (`172.16.0.16/29`) : **TCP 80 / 443** (HTTP/HTTPS)
* Vers le LAN (`192.168.0.0/24`) : **DROP**
* Vers le Routeur (`10.0.0.5`) : **DROP**
* Le reste : **DROP**
