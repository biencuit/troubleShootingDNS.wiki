# < Titre du travail >

- Auteur(s) :  Sébastien Carlier
- Date : 1/12/2025

## 1. Bug Report

Un bug report permet à l'utilisateur de documenter un problème afin que ceux qui s'occuperont de le résoudre disposent de suffisamment d'informations pour pouvoir reproduire le bug dans leur propre environnement de test.  


Il doit donc contenir les informations suivantes : 

- Infrastructure simulée sous GNS3 
- OS : Ubuntu 20.04
- Les circonstances dans lesquelles le bug s'est produit : mauvaise configurations.
- Le bug observé : le pc direction n'a pas d'adresse ip, pour cela il faut lancer le serveur dhcp, cependant il y a une erreur dans la config. ensuite, il y a un probleme lors du ping de www.google.com et de www.woodytoys.lab. Pour cela, il faut vérifier les fichiers de configurations du résolver et du SOA.

## 2. Collecte des symptômes

<img width="863" height="600" alt="Capture d&#39;écran 2025-12-01 085231" src="https://github.com/user-attachments/assets/c53494fb-319b-4a53-9e51-276dac9ef8c3" />

### Liste des outils

utils :

-ping 
-ps -A
-ip a

## 3. Identification et description du problème 

<img width="810" height="389" alt="Capture d&#39;écran 2025-12-01 085735" src="https://github.com/user-attachments/assets/ed385533-312d-4702-84a2-4e31f86772e4" />
<img width="815" height="534" alt="Capture d&#39;écran 2025-12-01 085826" src="https://github.com/user-attachments/assets/7c9fa754-934f-4eaf-89a6-e96976008579" />

<img width="447" height="729" alt="Capture d&#39;écran 2025-12-01 090439" src="https://github.com/user-attachments/assets/dd4017da-4c21-4596-8e43-8c7a9c04d0cb" />

## 4. Proposition de solution 

Pour le dhcp, il fallait supprimer /enter.
Pour le résolver, il fallait rajouter forward only; dans les deux zones.
Pour le SOA, il fallait supprimer allow-recursion none et ajouter le résolver dans listen on 

<img width="1034" height="883" alt="Capture d&#39;écran 2025-12
<img width="953" height="818" alt="Capture d&#39;écran 2025-12-01 090952" src="https://github.com/user-attachments/assets/d6a3c8fd-656a-4409-bbe7-a8ea80cf7272" />
-01 090840" src="https://github.com/user-attachments/assets/344eb5e3-4f1e-457c-8f07-e0557a4a6c3e" />
