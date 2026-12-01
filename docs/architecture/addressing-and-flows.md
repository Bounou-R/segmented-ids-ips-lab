# Plan d'adressage IPv4 et matrice de flux

## Plan d'adressage IPv4

* Nécessité d'avoir 120 hôtes disponibles au minimum pour le LAN
* Marge d'évolution à prendre en compte
* Masque choisi : `/24` pour 256 adresses (253 hôtes utilisables en retirant l'adresse réseau, la passerelle et le broadcast)
* Formule : $2^{32-24} = 256$

<img width="1232" height="685" alt="image" src="https://github.com/user-attachments/assets/2a874215-67e2-439b-b806-e4586aeba81d" />


## Matrice de flux (Default Deny)

<img width="1118" height="532" alt="image" src="https://github.com/user-attachments/assets/8096f3b2-2865-4c98-81db-0a9a4649fc5e" />

Note : *Tout flux non explicitement autorisé dans cette matrice est rejeté par défaut (DROP) et journalisé avec limitation de débit. Les paquets de retour des connexions établies (established, related) sont autorisés.*
