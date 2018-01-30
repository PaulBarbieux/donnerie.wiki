Le site est multilingue, configuré pour les deux langues courantes en Belgique : français et néerlandais.

Le site est fourni avec toutes les traductions. Néanmoins on peut décider de personnaliser ou enrichir les textes existants : voilà la raison d'être de cette documentation.

Les traductions se trouvent à plusieurs niveaux...

## Messages et libellés ##

### Principes ###

Les messages, libellés de formulaire d'encodage et quelques titres sont dans le code, écrits avec le format connu des programmeurs WordPress :
`__('Phrase pouvant être traduite avec une variable {0}', variable)`

Ces chaînes de caractères doivent être compilés en fichiers .mo : ce n'est pas automatique, on doit le faire nous-même.

Les fichiers qui nous intéressent se trouvent dans **/src/Locale/**.

### Création du default.pot ###

Si du texte traduisible a été modifié ou ajouté dans le code (par exemple on a ajouté un test de validation supplémentaire, avec un message d’erreur), le fichier modèle (POT) doit être recréé. C’est une sorte d’inventaire de tous les termes trouvés dans le code : il est la base pour créer chaque fichier de langue.

Il existe plusieurs manières de créer ce fichier, dont une avec Poedit : je n'ai jamais réussi à le faire correctement avec ce programme ! Heureusement CakePHP fournit une commande pour créer l'inventaire des traductions : vous pourrez l'exécuter si vous avez accès au mode commande de votre serveur web :

1. Ouvrir une fenêtre de commande (cmd en Windows).
2. Se positionner dans le dossier racine du site.
3. Lancer `bin\cake i18n extract --extract-core no`.
4. Plusieurs questions s’enchaînent : appuyer sur la touche d’entrée pour valider les dossiers d’entrée et de sortie. Répondez « y » aux autres questions.
5. La progression s’affiche et termine par une erreur, car le fichier existe déjà. Confirmer son écrasement : « y ».

### Mise à jour des fichiers de traduction ###

Quand le fichier maître (POT) est modifié, les fichiers de langues doivent être mis à jour. On le fait avec le freeware Poedit :
1. Lancez Poedit.
2. Ouvrez default.po se trouvant dans le répertoire de la langue à corriger. Par exemple src/Locale/fr_FR/default.po.
3. Mettre à jour le dictionnaire : Catalogue > Mettre à jour depuis un fichier POT. Choisissez le src/Locale/default.pot.
4. Suite au point 3, vous pouvez avoir des lignes en brun : Poedit suggère quelques traductions, à valider.
5. Du reste, il faut compléter la colonne droite « Traduction ».
6. Enregistrez.

Vos nouvelles traductions sont effectives dès publication de default.po.
Ou presque !

### Nettoyage du cache ###

Le site met en cache les traductions, et il est parfois nécessaire de supprimer quelques fichiers pour qu'apparaissent nos nouvelles traductions dans les pages. 
Supprimez dans **/tmp/cache/persistent/** les fichiers de nom myapp_cake_core_translations_default_...

## Textes d'information ##

Les grands textes, comme les FAQ, sont codés dans les pages. Le changement de langue se fait par un simple test sur le code langue : on trouve donc les deux versions linguistiques d'un texte dans la même page.

Ces pages se trouvent dans **/src/Template/Pages/** : les fichiers ont un suffixe ".ctp", mais il s'agit de fichiers PHP.

## Catégories et rues ##

Les catégories et les rues sont en base de données : on modifie ces textes dans les écrans d'administration intégrés au site.
