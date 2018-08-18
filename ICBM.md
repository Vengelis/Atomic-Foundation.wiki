# ICBM Wiki


***


# Installation et configuration des éléments:

## Installation du module:

Pour installer le module ICBM, vous allez devoir vous rendre dans le répertoire 'plugins/Skript/scripts/AtomicFoundation/' et déposer le skript ICBM ici.

Loadez le skript 'ICBM'

Vérifiez si les fichiers de configuration dans 'plugins/AtomicFoundation/' sont bien créés. Si ce n'est pas le cas, créez un fichier 'ICBM.yml' dans le répertoire 'plugins/AtomicFoundation/' et ajoutez le code suivant [Pastbin](https://pastebin.com/3wqfzx2M).

## Rendre compatible ICBM à CraftCore:

Vous êtes en mesure de rendre ICBM compatible à CraftCore. Pour cela, vous allez devoir télécharger le fichier de configuration de CraftCore sur se lien: [Configuration](https://github.com/Vengelis/Atomic-Foundation/blob/master/configurations/CraftCore/ICBMmecanics.yml)

## Faire vos propres fichiers de configuration:

Pour faire vos propres configuration de missiles et de craft, allez dans le répertoire de AtomicFoundation. Faites un dossier nommé à votre guise qu'on appellera 'VotreNomDeFichier'. Dans ce dossier, créez un fichier 'VotreNomDeConfig.yml'. Ensuite rendez vous dans le fichier skript 'ICBM.sk', allez dans la fonction 'ICBM_loader' et ajoutez cette ligne de code dans la fonction:
`ICBM_generate("VotreNomDeConfig","plugins/AtomicFoundation/VotreNomDeFichier/VotreNomDeConfig.yml")`

Reloadez le skript 'ICBM' et le tour est joué !


***

# En jeu:

### Dans les versions actuelles les structures ne sont possibles que quand elles sont construites vers le coté Est.

## Construire un silo:

Orientez vous sur le coté Est et suivez le paterne donné ci-dessous:

![Etape 1](https://image.noelshack.com/fichiers/2018/32/2/1533659131-2018-08-07-18-22-57.png)
![Etape 2](https://image.noelshack.com/fichiers/2018/32/2/1533659128-2018-08-07-18-23-18.png)
![Etape 3](https://image.noelshack.com/fichiers/2018/32/2/1533659128-2018-08-07-18-23-37.png)
![Etape 4](https://image.noelshack.com/fichiers/2018/32/2/1533659131-2018-08-07-18-24-08.png)

Assurez vous de ne pas avoir de blocs entre la zone vide de la structure, d'avoir mit des enclumes neuves et dans le bon sens ! Les probèmes risque de venir de là.

## Construire l'assembleur à missile:

Orientez vous sur le coté Est et suivez le paterne donné ci-dessous:

![Etape 1](https://image.noelshack.com/fichiers/2018/32/2/1533670835-2018-08-07-19-13-30.png)
![Etape 2](https://image.noelshack.com/fichiers/2018/32/2/1533670836-2018-08-07-19-14-41.png)
![Etape 3](https://image.noelshack.com/fichiers/2018/32/2/1533670833-2018-08-07-21-39-02.png)
![Etape 4](https://image.noelshack.com/fichiers/2018/32/2/1533670837-2018-08-07-21-39-16.png)
![Etape 5](https://image.noelshack.com/fichiers/2018/32/2/1533670831-2018-08-07-21-39-27.png)
![Etape 6](https://image.noelshack.com/fichiers/2018/32/2/1533670837-2018-08-07-21-39-41.png)

Assurez vous de ne pas avoir de blocs entre la zone vide de la structure, d'avoir mit des enclumes neuves et dans le bon sens ! Les probèmes risque de venir de là.

## Interface du silo:

L'interface du silo n'est pas difficile à prendre en main. Tout est expliqué.

Pour ouvrir l'interface du silo, vous allez devoir cliquer sur la plaque en fer. Cela va vous ouvrir une interface que celle-ci:
![Interface Silo](https://image.noelshack.com/fichiers/2018/27/4/1530809231-2018-07-05-18-37-10.png)

L'étoile du nether représente le processus du missile c'est à dire quand il est lancé vous allez pouvoir le suivre en temps réel sa position, ces coordonnées d'explosion, son état et plein d'autre paramètres.

Le bloc de redstone vous permettra de lancer la propulsion du missile. **Un missile lancé ne peut être arrété !**

Le nametag représente la fréquence de votre silo. Si vous utilisez une remote, vous allez devoir rentrer la fréquence et le mot de passe de connexion pour pouvoir utiliser le silo à distance.

Le dispenser vous permet de retirer le missile du silo.

## Lancer un missile:

Avant de lancer le missile, vous allez devoir le construire (CF. Assembleur). Une fois construit, cliquez avec l'item 'Missile' sur la plaque de en fer.

Un message vous sera envoyé avec toute les caractéristiques du missile:
![Caractéristiques du missile ](https://image.noelshack.com/fichiers/2018/32/2/1533671645-capture.png)

Ensuite vous allez devoir prendre une torche de redstone et la placer quelque part sur la map (dans une base par exemple :p) puis **cliquez dessus**. Si vous ne cliquez pas dessus et que vous lancez votre missile, il reviendra sur le silo et *explosera à son endroit de départ !* (Utile pour un suicide anticipé lol)

Ensuite vous n'avez juste qu'a cliquer sur le bloc de redstone et contempler le missile décoller et regarder le procéssus dans le silo.

## Construire un missile:

Vous n'avez juste à suivre la recette indiquée:

![Recette](https://image.noelshack.com/fichiers/2018/32/2/1533674509-2018-08-07-22-41-28.png)

Le craft des missiles a besoin des composants nommés en description (en lore). Une fois tous les items réunis, cliquez sur la flèche et vous avez votre missile !

## Lancer un missile:

La chose peut paraître simple mais finalement non ! 
En premier lieu, craftez vous une torche de redstone. Une fois cela fait, posez là à l'endroit où le missile doit exploser et cliquer sur cette dernière (très important sinon ça prend pas en compte la position !). Si vous cliquez dessus, des cordonnées vont apparaître. Cela veut dire que vous avez bien renseigné les coordonnées à tout vos silos !

Si vous êtes sur d'avoir renseigné vous coordonnées d'impacte, vous êtes pret à faire feu (cliquez sur le bloc de redstone dans le silo ou dans la remote) ! Si par malheur vous n'avez pas renseigné les coordonnées d'impacte le missile vous retombera dessus !

## Enregistrer une remote:

En premier lieu craftez la remote, ensuite cliquez dessus une fois. **Le changez pas d'item tant que vous n'avez pas fini la procédure !** Un message va apparaître pour vous demander la fréquence. Ouvrez votre silo, regardez la description du nametag et ecrivez ce qu'il a dans "Fréquence". Ensuite il va vous demander le mot de passe de fréquence à 4 chiffres. Ecrivez le mot de passe et le tour est joué ! Vous allez pouvoir contrôler votre silo à distance. 
Si vous ne voulez pas enregistrer de fréquence ou que vous voulez arrêter, écrivez dans le tchat "exit".