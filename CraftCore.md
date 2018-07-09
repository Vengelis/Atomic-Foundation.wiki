# CraftCore
## Créateur : uiytt

CraftCore est avant tout destiné aux dev de modules.
Il a comme fonction de permettre à tout les modules d'utiliser le même système de craft de départ au lieu d'avoir une table de craft et un système de craft différent pour chaque module.


***
## Dans le module (.sk) 

Un module utilisant CraftCore devra toujours avoir ça dans son code afin de bien initialiser les crafts :
 
### [Code à mettre](https://github.com/Gaby2907/AtomicBalistic/blob/master/Modules/CraftCore/Exemple/Exemple.sk)

Ligne 1 à 4 : Génère le fichier YAML contenant le craft (voir ci dessous pour le YAML) /!\ Le YAML devra toujours être téléchargé dans : "plugins/AtomicBalistic/CraftCore/Nomdumodule.yml"

Ligne 6 à 17: Système pour loader CraftCore si celui-ci n'est pas load et le while pour attendre durant le chargement. /!\ N'oubliez pas de modifier la ligne 18 en changeant le nom du module (ICI le module s'appelle Exemple).

Ligne 19: génère les crafts... le premier argument doit être le nom du module en minuscule, le deuxième doit être le chemin menant au YAML des crafts précédaient générer ligne 3 - 4


***
## Dans le YAML des crafts : 

### [YAML exemple](https://github.com/Gaby2907/AtomicBalistic/blob/master/Modules/CraftCore/Exemple/Exemple.yml)

Les 6 premières lignes sont obligatoires (voir le YAML Exemple pour les lignes et code).  
Ligne 1 : Rien de spéciale mais obligatoire  
Ligne 2 : La version, vous pouvez l'utiliser pour vérifier que le serveur a bien la dernière version des crafts  
Ligne 3 : Le nom de votre module  
Ligne 4 : Item représentant le module dans la table de craft de CraftCore (voir plus bas le système d'item et de la table  de craft)  
Ligne 6 : Permet de commencer la liste des crafts...  
Ensuite chaque craft utiliser le schéma de la ligne 7 à 10 (et 12 à 17):  
```
iron gear:
  result: --item:1 iron ingot --name:&ciron gear --lore:&7Un iron gear
  resources:
    - --item:4 iron ingot
```
Ici iron gear  représente l'ID du craft...
result: indique le résultat
et resources: indique les ressources nécessaires 


***
## Le système d'item
les items dans le YAML peuvent avoir jusqu'à 3 valeurs : 

--item: (obligatoire) ex: `--item:3 stone`

--name: nom personnalisé ex:`--item:3 stone --name:&ctest`

--lore: lore personnalisé ex:`--item:3 stone --lore:&etTest`

Un name peut aller avec un lore: 

`--item:3 stone --name:&ctest --lore:&4CECI EST UN LORE`

[EXEMPLE](https://github.com/Gaby2907/AtomicBalistic/blob/master/Modules/CraftCore/Exemple/Exemple.yml)


***
## Table de craft universel
![Base - 1 ](https://image.noelshack.com/fichiers/2018/27/7/1531082075-2018-07-08-22-33-28.png)
![Base - 2](https://image.noelshack.com/fichiers/2018/27/7/1531082075-2018-07-08-22-33-38.png)
![Base - 3](https://image.noelshack.com/fichiers/2018/27/7/1531082079-2018-07-08-22-33-49.png)