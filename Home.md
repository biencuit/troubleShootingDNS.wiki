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



### Liste des outils :

-ping 
-ps -A
-ip a

## 3. Identification et description du problème 

<img width="863" height="600" alt="Capture d&#39;écran 2025-12-01 085231" src="https://github.com/user-attachments/assets/1d20ae3d-f572-4b35-beb4-2f758955abef" />

## 4. Proposition de solution 

Pour le dhcp, il fallait supprimer /enter.
Pour le résolver, il fallait rajouter forward only; dans les deux zones.
Pour le SOA, il fallait supprimer allow-recursion none et ajouter le résolver dans listen on 
