# Etapes pour effectuer un interfaçage entre un programme Java pour accéder via IMAP / POP /SMTP sur Exchange Office 365.

Cette page explique la configuration au niveau azure pour autoriser l'accès.


## Obtenir un compte Développeur Microsoft
Il est possible d'obtenir un compte de développement microsoft gratuit à l'adresse suivante https://developer.microsoft.com/en-us/microsoft-365/dev-program
La mise à disposition peut prendre quelques jours, suivant les disponibilités du service.
Le compte est annoncé comme disponible 90 jours, renouvelable.

## 1 - Créer l'utilisateur dans l'AD Azure
![image](https://user-images.githubusercontent.com/113442663/226551325-997c7f6e-0113-418e-918a-2ff53365364a.png)

![image](https://user-images.githubusercontent.com/113442663/226919738-544a9400-da09-4772-bec0-c21569e85d48.png)
**ATTENTION : Sans lieu d'utilisation, il ne sera pas possible d'attribuer une licence à l'utilisateur **

**ATTENTION : Si l'utilisateur n'est pas créé AVANT la connection dans les scripts PowerShell, il ne sera pas accessible lors du `Add-MailboxPermission` **

### Lui attribuer une licence
![image](https://user-images.githubusercontent.com/113442663/226915443-97a55fa5-f55e-469b-8e17-8ad5d5efa19c.png)

![image](https://user-images.githubusercontent.com/113442663/226915932-e8fb99b9-0594-46b1-accc-2a5327754bc0.png)

![image](https://user-images.githubusercontent.com/113442663/226916070-e98904d6-5996-4ea6-be50-ff49c941bb8f.png)

## 2 - Créer l'inscription d'application
![image](https://user-images.githubusercontent.com/113442663/226882104-abedecde-ab2e-48b1-b51a-71b13308eaac.png)

![image](https://user-images.githubusercontent.com/113442663/226915586-6889ef20-ed9f-47f0-9ef7-0afafe8eaba4.png)


![image](https://user-images.githubusercontent.com/113442663/226888526-4c4342c7-0d2a-49b4-90e5-92be13172f25.png)


![image](https://user-images.githubusercontent.com/113442663/226882661-6820d002-a7fd-4548-9180-6e3d9fa7ce79.png)

## 3 - ajouter un 'Secret' : mot de passe d'accès 
![image](https://user-images.githubusercontent.com/113442663/226882885-cabcbe1c-b4b6-4642-98af-cfc309fdebc7.png)

![image](https://user-images.githubusercontent.com/113442663/226883289-dbfa9113-8d8c-43e9-83b0-34c02f32e7f9.png)
![image](https://user-images.githubusercontent.com/113442663/226883645-51c2f83f-336f-40c2-8044-aa0533a3df4b.png)

**ATTENTION : enregistrer la valeur : ce sera la seul fois ou il sera affiché et n'est pas récupérable par la suite **

![image](https://user-images.githubusercontent.com/113442663/226883928-dc6cc8ff-fe61-4f05-a2bd-609d17ca09f0.png)

## 3 - Attribuer les autorisations à l'application inscrite
![image](https://user-images.githubusercontent.com/113442663/226887323-c8f3bf29-c2b3-49fa-9212-c1236ada460f.png)

![image](https://user-images.githubusercontent.com/113442663/226887582-4b3c4ae8-4dd3-41dd-93ca-e1adca4e7a96.png)

![image](https://user-images.githubusercontent.com/113442663/226887838-39fbbac5-aae5-4861-8dbf-7b83e8e9b084.png)

![image](https://user-images.githubusercontent.com/113442663/226888094-e7c65ae3-aeab-443b-9eb9-dad3508091a9.png)

![image](https://user-images.githubusercontent.com/113442663/226888859-e817f8af-0241-4a86-ace2-3c03c0d7132c.png)

![image](https://user-images.githubusercontent.com/113442663/226889976-04668711-3bca-4005-b08e-6ad2ffb0bf9c.png)

![image](https://user-images.githubusercontent.com/113442663/226891881-c01515ff-7d71-45f7-b1a3-9a3f3b5e3a4f.png)

![image](https://user-images.githubusercontent.com/113442663/226892682-4e7461bb-db64-4503-97a4-e4b6ac044a28.png)

![image](https://user-images.githubusercontent.com/113442663/226892878-713c5269-7677-4d89-9770-e11a02376226.png)

![image](https://user-images.githubusercontent.com/113442663/226893055-80616d20-3317-4f44-ae36-96ed05a2af37.png)

![image](https://user-images.githubusercontent.com/113442663/226893329-5d9c1a15-6b97-4a3a-a8f7-
937256e1d2a8.png)

![image](https://user-images.githubusercontent.com/113442663/226893517-610e83da-5f5e-4f11-9847-544ccec6c3a9.png)

![image](https://user-images.githubusercontent.com/113442663/226893630-3c0e2c28-9289-4f17-ac53-349c8e288832.png)

![image](https://user-images.githubusercontent.com/113442663/226893817-a3cf3129-591c-4757-8d24-d640f83adba3.png)

![image](https://user-images.githubusercontent.com/113442663/226893945-37fb2ee6-5b42-45e2-b620-f123ffc190b1.png)

![image](https://user-images.githubusercontent.com/113442663/226894065-291de84d-b5c4-48cd-abd9-e9c16c70330d.png)

![image](https://user-images.githubusercontent.com/113442663/226894422-6650b681-c76a-4e5b-a9dd-695ed732d8f9.png)

Voici la configuration des autorisations finales

![image](https://user-images.githubusercontent.com/113442663/226894580-5f27f02f-3993-4037-b842-973ef6180ff9.png)

## 4 - Ajouter les autorisations complémentaires via PowerShell

Il y a une configuration complémentaires des accès à effectuer via des commandes en ligne de commandes via Powershell

### 4.1 - Exécuter PowerShell en mode administrateur
![image](https://user-images.githubusercontent.com/113442663/226899672-302918d5-c0bf-4873-a9b9-68db09dc0622.png)

### 4.2 - Installer les modules nécessaires

``Install-Module -Name ExchangeOnlineManagement``

``Install-Module Microsoft.Graph``

``Install-Module -Name AzureAD``

### 4.3 - Autoriser l'utilisateur à éxecuter tous les scripts 
Certains scripts ne sont pas signés mais doivent pouvoir être éxecutés 
`Get-ExecutionPolicy -Scope CurrentUser`

`Set-ExecutionPolicy -ExecutionPolicy Bypass`

![image](https://user-images.githubusercontent.com/113442663/226901638-96e81b81-e3f0-49d6-8ec3-4f681034d22f.png)

### 4.4 - Charger les modules 
![image](https://user-images.githubusercontent.com/113442663/226903179-776cb8be-030a-41be-9a26-b54779eb4be5.png)

### 4.5 - Se connecter à l'AD avec un compte administrateur de l'AD
![image](https://user-images.githubusercontent.com/113442663/226903899-6beaf45e-dd03-47a1-bddc-650a48b4d077.png)

`Connect-AzureAd -Tenant f11ef012-f68e-433c-af22-8e*******d3`

![image](https://user-images.githubusercontent.com/113442663/226904712-4c21f010-3cab-4e1f-83f3-06d5a9421921.png)

### 4.6 - Se connecter à Exchange Online avec un compte administrateur 

`Connect-ExchangeOnline -Organization f11ef012-f68e-433c-af22-8e*******d3`

![image](https://user-images.githubusercontent.com/113442663/226906077-e7f166b0-0195-42a6-a085-3eaf0c878753.png)

### 4.7 - Récupérer les informations relatives à notre inscription d'application
![image](https://user-images.githubusercontent.com/113442663/226906624-5c0b4701-8954-48ad-bd61-0c71754ae176.png)

` $aspd = Get-AzureADServicePrincipal -SearchString "OAUTH Mailer"`

` $aspd | fl"`
affiche les paramètres récupérés

![image](https://user-images.githubusercontent.com/113442663/226907599-66261174-8681-4d5f-a7f9-cbfaaa732d1a.png)

### 4.8 - Donner les autorisations d'accès sur la boite mail à l'application enregistrée

`Add-MailboxPermission -Identity "mailer@315xff.onmicrosoft.com" -User $aspd.ObjectId -AccessRights FullAccess`
![image](https://user-images.githubusercontent.com/113442663/226921077-74eef14b-1221-4d17-9747-e7ac071a0e3e.png)

## 5 - Informations à reprendre pour 

### 5.1 - TENANT ID
![image](https://user-images.githubusercontent.com/113442663/226931337-55271f46-73a6-49c7-b4c3-a4633b8843dd.png)

### 5.2 - application ID & secret 
![image](https://user-images.githubusercontent.com/113442663/226932836-710c8a06-2c06-4768-bb77-746271e6bf2b.png)

le secret est celui enregistré lors de la création de l'inscription d'application

### 5.2 - adresse mail  


