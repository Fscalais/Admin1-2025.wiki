# Troubleshooting DNS 2
* Auteur : Scalais Florian
* Date : 25 Novembre 2025
* Usage des IAG : Aucun


***

# Version initiale  
https://github.com/Fscalais/Admin1-2025/wiki/Troubleshooting-DNS/df4dbf7e8d0ac0c13ccca8910cc9cbf2fea839c3



## Bug report
Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  
* Echec DNS local mais pas public  
<img width="746" height="641" alt="image" src="https://github.com/user-attachments/assets/5ac09ffe-d5d2-4be4-8ad6-c6b95406f888" />
<img width="1289" height="496" alt="image" src="https://github.com/user-attachments/assets/f2e2b0ed-cd47-4672-982b-8c4cca54b710" />  

On peut voir que pour google.com le Status est "NoError" et que pour "www.woodytoys.lab" le Status est "NXDOMAIN". Ce qui veut dire que l'accès Internet et le forwarding global de résolveur fonctionnent. Mais que le résolveur ne sait pas où trouver le domaine interne.  



1. Vérification des ips des clients.  
On peut voir que les clients ont bien un ip chacun ce qui veut dire que ce n'est pas un problème de connectivité.  

<img width="1629" height="579" alt="image" src="https://github.com/user-attachments/assets/2043617f-140d-46d3-a753-2a31b89dc584" />  

## Correction DNS  
1. Ecoute sur le serveur SOA (192.168.0.3)  
Le serveur BIND était configuré avec listen-on { 127.0.0.1; }; ce qui veut dire qu'il ne répond qu'à lui même. C'est à cause de ça que le résolveur ne pouvait pas obtenir de réponse du SOA tant que cette ligne n'était pas corrigé --> listen-on { any; };.  
 
<img width="984" height="607" alt="image" src="https://github.com/user-attachments/assets/5f52aac4-b633-47e2-ae7f-3f4e4d198027" />

!!! N'oubliez pas de reload à chaque changement de configuration avec la commande "rndc reload" !!!  

2. Le serveur n'était pas configuré pour gérer le domaine.  
<img width="786" height="335" alt="image" src="https://github.com/user-attachments/assets/1dba9ac9-483f-41d4-be4a-29c948cd6ace" />  

**Configuration du forwarding sur le résolveur (192.168.0.2)**  

<img width="809" height="519" alt="image" src="https://github.com/user-attachments/assets/3594f6db-e270-4973-81dc-8b26cfe9bc94" />  

3. Enregistrements DNS ( Resource Records) pour le domaine woodytoys.lab  
Ce fichier est essentiel, il sert de registre officiel pour tous les noms et adresses IP du domaine woodytoys.lab.  
* L'enregistrement www qui dit que le nom www.woodytoys.lab doit être traduit en 192.168.0.4.  
* L'enregistrement SOA dit que ce serveur (192.168.0.3) est l'autorité pour cette zone.  
* L'enregistrement NS dit que soa.woodytoys.lab est le serveur de noms pour le domaine.  

<img width="1050" height="613" alt="image" src="https://github.com/user-attachments/assets/6e6ec6b5-f157-47df-8ff6-c48bc1d2646a" />


4. Configuration de BIND sur le résolveur (192.168.0.2).  
Il gère les différentes zones de nom de domaine.  
 
<img width="575" height="676" alt="image" src="https://github.com/user-attachments/assets/95a471a5-a056-469a-a6c5-fd0d0d38d453" />


La zonne reverse était configuré comme type forward; ce qui créait un conflit empêchant le forwarding de la zone woodytoys.lab de fonctionner correctement. C'est pour cette raison que j'ai mis en commentaire cette zone reverse.  



!!! N'hésitez pas à nettoyer le cache car j'ai eu beaucoup de changement qui ne se sont pas mis à jour à cause de ça. ("service named stop", "rm -rf /var/cache/bind/*", "service named start").  

## Validation finale  

La commande "dig @192.168.0.2 www.woodytoys.lab" est censée renvoyer status "NOERROR".  

<img width="1639" height="176" alt="image" src="https://github.com/user-attachments/assets/0f1911e8-22ec-4e94-9329-1ee2ef02e8a4" />

<img width="811" height="536" alt="image" src="https://github.com/user-attachments/assets/bc9a3715-d44e-4892-ad3c-b9338d54bb98" />

## Conclusion  
Le rapport confirme que les problèmes liés aux services locaux étaient dû au serveur DNS. Le troubleshooting a permis d'identifier et de corriger les points suivants :   
* Ecoute SOA : Le serveur d'autorité (192.168.0.3) était isolé du réseau local par la directive listen-on.  
* Problème de zone : Le domaine interne woodytoys.lab n'atait pas déclaré et l'enregistrement www manquait sur le serveur SOA.  
* Problème de forwarding : Le résolveur (192.168.0.2) ne déléguait pas correctement les requêtes locales à cause de la configuration de la zone inverse.  

Après un nettoyage final du cache BIND (voir plus haut), le système DNS fonctionne de manière optimale.  
