# Spécification du serveur web DMZ et préparation de l'environnement cible

* **Auteur :** Jules (`@j-jules`)
* **Tâche associée :** [#23 — T1.4 Spécification du serveur web DMZ et préparation de l'environnement cible](https://github.com/vincentdchps/segmented-ids-ips-lab/issues/23)
* **Jalon :** Livrable 1 — Éléments prévisionnels du projet
---
Serveur Web : Debian 13.8.0 netinst + CLI
	
    vCPU : 2
    RAM : 4 Go
    Disque : 20 Go
    Cartes réseau : DMZ
    Hostname : serv-web

On a choisi Apache parce qu'il gère nativement le PHP, ce qui nous permet de déployer notre site rapidement sans configuration supplementaire. Apache est aussi facile à prendre en main et ses fichiers de logs sont clairs pour facilement repérer les tentatives d'attaque pendant nos tests.
Documentation Apache HTTP Server

application cible: OWASP Mutillidae II

Pour simuler un vrai service exposé en DMZ, on utilisera OWASP Mutillidae II, une application web open source volontairement vulnérable qui tourne sur une stack classique (Apache, MariaDB, PHP). Elle est pleine de nombreuses failles courantes (injections SQL, failles XSS, upload non sécurisé et d'autres) et propose plusieurs niveaux de difficulté. 

https://github.com/webpwnized/mutillidae
