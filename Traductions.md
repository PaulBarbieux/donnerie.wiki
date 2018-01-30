Le site est multilingue, configuré pour les deux langues courantes en Belgique : français et néerlandais.
Les traductions se trouvent à plusieurs niveaux...

Le site est fourni avec toutes les traductions. Néanmoins on peut décider de personnaliser ou enrichir les textes existant : voilà la raison d'être de cette documentation.

## Messages et libellés ##

### Principes ###

Les messages, libellés de formulaire d'encodage et quelques titres sont dans le code, écrit avec le format connu des programmeurs WordPress :
`__('Phrase pouvant être traduite avec une variable {0}', variable)`

Ces chaînes de caractères doivent être compilés en fichiers .mo : ce n'est pas automatique, on doit le faire nous-même.

Les fichiers qui nous intéressent se trouve dans **/src/locale/**.

### Création du default.pot ###

Si du texte traduisible a été modifié ou ajouté dans le code (par exemple on a ajouté un test de validation supplémentaire, avec un message d’erreur), le fichier modèle (POT) doit être recréé. C’est une sorte d’inventaire de tous les termes trouvés dans le code : il est la base pour créer chaque fichier de langue.

Il existe plusieurs manières de créer ce fichier, dont une avec Poedit : je n'ai jamais réussi à le faire correctement avec ce programme ! Heureusement CakePHP fournit une commande pour créer le l'inventaire des traductions : vous pourrez l'exécuter si vous avez accès au mode commande de votre serveur web :

1. Ouvrir une fenêtre de commande (cmd en Windows).
2. Se positionner dans le dossier racine du site.
3. Lancer `bin\cake i18n extract --extract-core no`.
4. Plusieurs questions s’enchaînent : appuyer sur la touche d’entrée pour valider les dossiers d’entrée et de sortie. Répondez « y » aux autres questions.
5. La progression s’affiche et termine par une erreur, car le fichier existe déjà. Confirmer son écrasement : « y ».