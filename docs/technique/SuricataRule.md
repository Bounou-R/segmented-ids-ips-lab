Suricata est un moteur open-source de détection et de prévention d'intrusion IDS/IPS développé par l'Open Information Security Foundation.  

Suricata utilise des ensembles de règles, qui se composent d'une action, c'est-à-dire une réaction de Suricata par rapport à la règle que nous avons créée selon certaines options qui déterminent les comportements propres à notre architecture réseau, d'une en-tête qui définit le protocole, les adresses IP, les ports et la direction du trafic. Nous pouvons également utiliser des jeux de règles déjà créés, parmi eux, Emerging Threats Open, un jeu de règles gratuit, compatible avec Suricata et contenant des exemples de signatures permettant de détecter différentes menaces.  

Le choix des règles doit être adapté à l'architecture réseau et aux objectifs de sécurité du projet. On doit prendre en compte la segmentation de notre réseau pour établir des ensembles de règles entre les zones EXT, DMZ et LAN.  

De ce fait, je propose dans un premier temps de sélectionner des règles permettant de détecter les activités suspectes provenant du réseau EXT, comme les tentatives de reconnaissance et les scans de ports.  

Dans un second temps, nous devons nous pencher sur les règles pour la DMZ, notamment sur les communications suspectes entre le réseau EXT et la zone DMZ, de même pour la zone DMZ et LAN, afin de prévenir une quelconque communication suspecte entre la zone DMZ et LAN.  
Pour ce qui est de la zone LAN, il faudra réfléchir à des règles permettant le bon fonctionnement local du réseau, comme repérer les activités inhabituelles.  

Pour créer ces règles, nous utiliserons notamment Emerging Threats, que nous pourrons compléter avec nos propres règles.  

Pour évaluer nos règles, nous devrons comparer la latence, la fiabilité et le risque de coupure en cas de panne de la sonde.  

Nous devrons par ailleurs mesurer le taux de détection, soit le nombre d'attaques recensées par nos règles par rapport à celles réalisées, les faux positifs, où nous devons mesurer le nombre de fois que nous avons eu une alerte alors qu'il n'y avait aucune raison et le temps de réaction qui correspond au délai qu'il y a entre le début de l'attaque et le début de l'alerte.
