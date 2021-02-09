# Hardware

Le serveur est une machine virtuelle qui tourne sous VMWare 16 Pro.

# OS

L'OS du serveur est un **_Microsoft Windows Server 2003 STD SP2_**.

![OS - OS du serveur](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/OSSRV.PNG)

# Services

## DHCP

Le DHCP contient une plage d'adressage IP : **10.1.1.40 à 10.1.1.199**.

![DHCP - Configuration réseau de l'infrastructure](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/DHCP.PNG)

Le DHCP contient une configuration étendue, que voici : 

![DHCP - Option étendues](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/DHCP_OptionEtendue.PNG)

## AD

L'AD (Scuolapro.local) contient l'ensemble des machines, des serveurs ainsi que des utilisateurs et des groupes de sécurité. Ci dessous un aperçu du panneau visible dans l'AD, avec les différentes **Unités d'organisations** qui se partagent en départments distincts. Chaque départements contient le groupe de sécurité en accord ainsi que les utilisateurs qui font partie de ces mêmes départements.

![AD - OU et arborescence AD](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/ActiveDirectory.jpg)

Il existe des groupes qui sont cependant sans membres, alors que d'autre en contiennent. Voici les illustrations dans le même ordre : 

![AD - Groupes sans membres](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/Groupe%20sans%20membres.PNG)
![AD - Groupes avec membres](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/Groupes%20avec%20membres.PNG)

## DNS

Le Service DNS n'a pas de configuration en particulier.
![DNS - Nom de domaine](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/DNS.PNG)

## File Server

Un serveur de fichier pour chaque utilisateur est créé. 
Chaque dossiers sont actuellement vide, excepté le dossier de **Tim Brown**, qui contient 2 dossiers.

![File Server - Dossier par profil](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/Profil_DossierPerso.PNG)
![File Server - Tim Brown's folder](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/Folder%20Tim.PNG)

# Raid 5

Un Raid de type 5 est installé sur le serveur, comme illustré ci-dessous : 

![RAID5 - Raid 5 du serveur](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/RAID5.PNG)