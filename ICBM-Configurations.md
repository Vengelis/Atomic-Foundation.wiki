Si vous êtes ici c'est pour créer vos propres configurations de missiles et de craft. Suivez toute les étapes une à une.

##  Où créer la configuration pour faire ces missiles ?

Rendez vous dans le répertoire "plugin/AtomicFoundation". Faite un nouveau dossier que vous nommerez par grand hazarre et juste pour s'y retrouver "ICBM. Ensuite créez un fichier nommé "VotreConfig.yml" (donnez lui un nom bien sûr xD)

##  Comment créer un missile ?

Si vous ouvrez ICBM.yml dans le répertoire "plugin/AtomicFoundation" vous allez voir qu'il existe déjà un modèle. faite un Copy/Paste dans votre configuration et adaptez à votre manière.

Sinon suivez l'exemple:
(Mettez ça dans la catégorie ICBM.Missile)
```
NomTechniqueDeVotreMissile:
#       Name: Nom de votre missile
#       Force: Nombre entier positif
#       Frappe: Nombre entier positif
#       Classe: Conventionnel/Incendiaire/Breche/Cluster/Thermobarique/Nucleaire/AntiMatiere
#       Type: Roquette/IRBM/ICBM
```

##  Comment créer un craft de missile ?

Toujours dans votre dossier config à vous (ou même l'original) suivez l'exemple:
(Mettez ça dans la catégorie ICBM.Recipe)

Dans ICBM.Recipe.item mettez ça (vous devez le mettre qu'une fois):
```item: --item:1 tnt --name:&cNemesis --lore:&7Craftez les missiles de Nemesis```
--item: Item qui sera en bas de l'assembleur (icone)
--name: Nom de votre configuration
--lore: Description de votre configuration
Dans ICBM.Recipe.Missile mettez ça:
```
NomDeVotreMissile:
    desc: Mettre son type et sa classe de préférence 
    
    # Result: 
    #    --item:1 -> Toujours mettre une fleche pour un missile ! Sinon mettez autre chose si vous le souhaitez.
    #    --name: &6(1)|(2) -> (1): nom exacte de votre configuration - (2): nom technique exacte de votre missile 
    result: --item:1 arrow --name:&6Nemesis|FIM-92-Stinger  

    resources:
        - --item:5 tnt
        - --item:1 arrow 
```

```
NomTechniqueDeVotreMissile:
#       Name: Nom de votre missile
#       Force: Nombre entier positif
#       Frappe: Nombre entier positif
#       Classe: Conventionnel/Incendiaire/Breche/Cluster/Thermobarique/Nucleaire/AntiMatiere
#       Type: Roquette/IRBM/ICBM
```

Si vous ne comprenez pas, suivez cet exemple: [Exemple.yml](https://github.com/Vengelis/Atomic-Foundation/blob/master/Modules/ICBM/Exemple.yml)

## Charger sa configuration:

Pour charger votre configuration, il suffit de rajouter dans le skript ICBM cette ligne le nombre de fois que vous avez de configuration:

```ICBM_generate("VotreNomDeConfig","plugins/AtomicFoundation/VotreNomDeFichier/VotreNomDeConfig.yml")```

Faite la commande `/af modules reload ICBM` et le tour est joué !