# Troubleshooting Web  

Auteur(s) : Scalais Florian  
Date : 12/01/2026  
Usage des IAGs : Correction orthographe et syntaxe.  

## Bug report  
<img width="916" height="663" alt="image" src="https://github.com/user-attachments/assets/378665c3-0aef-4d02-9102-0ff5d2504fca" />  

L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.   

Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.   

## Collecte des symptômes  
<img width="769" height="88" alt="image" src="https://github.com/user-attachments/assets/664c843c-0929-47da-a06c-e14eaf21e6a4" />   

Le serveur dit que la ressource www.woodytoys.lab n'existe pas. Pourtant ...    

<img width="761" height="250" alt="image" src="https://github.com/user-attachments/assets/657b68ff-fa17-4134-9649-29be32cc8a89" />   

Index.html fonctionne.    

## Identification et description du problème   
Le serveur cherche un fichier autorisé qui devrait s'appeler "index.html" mais il ne le trouve pas donc on va aller voir dans "sites-enabled".   
  
<img width="829" height="584" alt="image" src="https://github.com/user-attachments/assets/4c20debf-536a-46cb-b08a-6541987ca7d0" />    

Nous pouvons voir que la ligne DirectoryIndex est suivie de home.html alors que le fichier du site s'appelle index.html.  

Donc c'est un problème de cohérence de nommage de fichier. Le fichier html s'appelle index.html alors que dans la DirectoryIndex, qui est la page de redirection que le serveur envoie par défaut, le fichier s'appelle home.html.  

## Proposition de solution  

2 solutions sont possibles ici : soit on change la ligne DirectoryIndex par index.html, soit on change le nom du fichier index.html par home.html. J'ai choisis de changer la ligne DirectoryIndex qui n'est peut-être pas la meilleure option si on ajoute des sites par la suite mais qui dans ce cas là m'a semblé plus simple pour un fonctionnement rapide.  

<img width="683" height="252" alt="image" src="https://github.com/user-attachments/assets/86e02e52-1238-42ac-b2c6-7f98d3df63ab" />    

On peut voir que en remplaçant juste le nom, on a bien accès au site www.woodytoys.lab.  





