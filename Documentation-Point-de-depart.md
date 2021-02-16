# Schéma réseau 

![Schéma réseau](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/SCH_Reseau.PNG) 


# Serveur
## Configuration DHCP

![DHCP](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/SCH_DHCP.PNG)

## AD 
Ci-dessous, un schéma de l'AD avec l'architecture des Unités d'Organisations

![AD](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/SCH_AD.PNG)

## Raid
Le raid 5 du serveur est un raid physique.

![RAID 5](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/SCH_RAID5.PNG)

## File server
Ci-dessous, les dossiers partagés du serveur aux utilisateurs.

![File Server](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/SCH_FILESRV.PNG)

# Imprimantes
Voici un diagramme qui schématise les imprimantes qui sont connectées au réseau 10.1.1.1 : 

![Diagramme printer](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/DiagrammeImprimantes.png)

# Client / User
Voici un flowchart du fonctionnement des scripts logon écrit en Virtual Basic :

![ICT158/Img - WIKI/ScriptLogon.png](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/ScriptLogon.png)

# Matériel Client

Les clients sont équipés de trois types de machines :

* Laptops
    * Dell Latitude E6510
    * Dell Latitude E6530
* Desktops 
    * Dell Optiplex 990



## Configuration hardware des clients

### Dell Latitude E6510

| Pièce    | Spécifications           |
| -------- | ------------------------ |
| CPU      | Intel Core i5 @2.40GHz   |
| Ram      | 4GB DDR3 @1333MHz        |
| Stockage | HDD 500GB 5400RMP        |
| OS       | Windows 7 Entreprise x64 |



### Dell Latitude E6530

| Pièce    | Spécifications           |
| -------- | ------------------------ |
| CPU      | Intel Core i5 @2.7GHz    |
| Ram      | 8GB DDR3 @1333MHz        |
| Stockage | HDD 500GB 5400RPM        |
| OS       | Windows 7 Entreprise x64 |



### Dell Optiplex 990

| Pièce    | Spécifications                |
| -------- | ----------------------------- |
| CPU      | Intel Core i7-2600S @ 2.80GHz |
| Ram      | 4GB DDR3 @1333MHz             |
| Stockage | HDD 500GB 7200RPM             |
| OS       | Windows 7 Entreprise x64      |



## Logiciels installés

Hormis les logiciels Windows quelques logiciels et services sont installés.

* Adobe Acrobat Reader DC
* Avira Antivirus
* Les services Bonjour de Apple
* Gadwin PrintScreen (64-Bit)
* Microsoft .NET Framework 4 Client Profile
* Microsoft Office Professional Edition 2003
* Microsoft Visual C++ 2008 Redistribuable (x86 & x64)
* Module linguistique Microsoft .NET Framework 4 Client Profile FRA
* Mozilla Firefox 49.0.1 (x86 fr)
* Mozilla Maintenance Service
* PDFCreator
* UnltraVnc
* XMind 7.1 Update 1



## Configuration réseau des clients

|                       |                       |
| --------------------- | --------------------- |
| Suffixe DNS           | scuolapro.local       |
| DHCP activé           | Oui                   |
| Adresse IPV4          | 10.1.1.40 - 199 (DHCP)|
| Masque de sous-réseau | 255.255.255.0 (/24)   |
| Passerelle par défaut | 10.1.1.1              |
| Serveur DHCP          | 10.1.1.20             |

# Hardware serveur

Les spécifications du serveur sont des milieu de gamme, car non définit de base.

**Chipset** - Intel 5000P Chipset

**Memory** -  2GB PC2-5300 Fully Buffered DIMMs (DDR2-667)

**Network Controller** - Embedded Dual NC373i Multifunction Gigabit Network Adapters with TCP/IP Offload Engine, including support for Accelerated iSCSI through an optional ProLiant Essentials Licensing Kit

**Storage Controller** - Smart Array P400 Controller with 256MB cache (RAID 0/1/5)

**Storage Capacity** - Internal 4.0TB (8 x 500GB SATA SFF)

**Graphics** - Integrated ATI ES1000 1280 x 1024 x 16 M color (32MB video standard)

https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c00712808

# OS serveur

L'OS du serveur est un **_Microsoft Windows Server 2003 STD SP2_**.

![OS - OS du serveur](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/OSSRV.PNG)

## Profils Itinérants
Tous les profils itinérants sont crée dans le partage `\\\ICT158-SRV03-1\Profils$`

### Autorisation de partage
Admins du domaine : CT

Utilisa. du domaine : M

### Autorisation NTFS
Administrateurs : CT

Utilisa. du domaine : M
***
## Dossier personnel
Tous les dossiers personnels des utilisateurs sont créer dans le partage `\\\ICT158-SRV03-1\Utilisateurs$ `avec la lettre U: attribuée

### Autorisation de partage
Admins du domaine : CT

Utilisa. du domaine : M

### Autorisation NTFS
Administrateurs : CT
***
## Dossiers Service

Il y a aussi un dossier pour chaque service de l'entreprise, dans le partage `\\\ICT158-SRV03-1\Services`
Chaque sous-dossiers du dossier Service représente un des secteur de l'entreprise

### Autorisation de partage
Admins du domaine : CT

Utilisa. du domaine : M

### Autorisation NTFS
Chaque sous-dossier porte une autorisation NTFS pour le service équivalent. 
