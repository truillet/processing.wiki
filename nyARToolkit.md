Utiliser nyARToolkit

# Installation
Aller sur la page de [nyARToolkit](https://github.com/nyatla/NyARToolkit-for-Processing/releases) le fichier zip de la dernière version de _nyARToolkit _(septembre 2017) ([Lien direct](https://github.com/nyatla/NyARToolkit-for-Processing/releases/download/latest/nyar4psg.zip)).

Dézipper le fichier dans le répertoire _libraries_ dans le répertoire de votre emplacement de sketchbook --> vous devriez avoir un nouveau répertoire _nyar4psg _qui apparaît dans ce répertoire. Relancer _Processing _et c'est prêt !


# Créer un modèle à partir d'une image

Ouvrir à partir des exemples (Menu "_Fichier | Exemples..._", sous répertoire "_Contributed Libraries | nyar4psg_") le fichier **nftFilesGen** (cf. Figure 1). Lancer le sketch.

<img src="https://github.com/truillet/processing/blob/master/images/nyar4psg_repertoire.png" width=200 alt="interface nftFilesGen">

**Figure 1** - Lancer ntfFilesGen 

Il faut maintenant créer les modèles à partir d'un fichier image (que nous appellerons "_fichier_") . Importer une image (Menu "_Import | Load image_") et appuyer sur le bouton "_Make Feature Set_" (cf. Figure 2). 3 fichiers vont être créés : _fichier_.iset, _fichier_.fset et _fichier_.fset3

<img src="https://github.com/truillet/processing/blob/master/images/nyar4psg_nftFileGenerator.png" width=500 alt="interface nftFileGenerator">

**Figure 2** - l'interface ntfFileGenerator

Exporter ensuite les données (Menu "_Export | Save Feature Set files_")

# Un exemple de code

Placer enfin les fichiers générés dans le répertoire "_data_" de votre sketch. Vous trouverez ci-dessous un exemple de code. 

Télécharger l'exemple suivant --> [NFT_upssitech.zip](https://github.com/truillet/processing/blob/master/exemples/avance/NFT_upssitech.zip) <-- avec le fichier image à reconnaître ici --> [upssitech.png](https://github.com/truillet/processing/blob/master/images/upssitech.png) <-- Lancer le sketch (cf. Figure 3)

<img src="https://github.com/truillet/processing/blob/master/images/sketch.png" width=400 alt="Un exemple de reconnaissance">

**Figure 3** - Un exemple de reconnaissance