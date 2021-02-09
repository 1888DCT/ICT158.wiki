## Utilisateurs et groupes

Les utilisateurs et les groupes sont organisés en 7 UO qui représente les différents secteurs de l'entreprise.

Voici l'arborescence de l'active directory

![ArborescenceAD](https://github.com/1888DCT/ICT158/blob/main/Img%20-%20WIKI/ActiveDirectory.jpg)

Dans chaque UO ce trouve un groupe et un utilisateur.
***
## Script logon
Sur le serveur il y a un logon script par Groupe/Secteur de l'entreprise, tous rédigé en Virtual Basic.
Tous les scriptes sont identiques sur leurs utilités et se trouvent tous dans `C:\WINDOWS\SYSVOL\sysvol\Scuolapro.local\scripts` 

En résumé, les scripts configures la session d'un utilisateur lors de sa connexion.
Actions du script logon:
* Map le drive E: avec `\\\ICT158-SRV03-1\Services\[nom du service]`
* Installe l'imprimante `\\\ICT158-SRV03-1\HP_[Nom du service]` en tant qu'imprimante par défaut
***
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

Exemple:

Dossier : Service/IT
Le groupe IT à le droit de modification, mais aucun autre groupes l'a (outre administrateur)

***