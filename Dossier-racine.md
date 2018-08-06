CakePHP permet d'_imerger_ le code "core", càd dans des répertoires à côté du répertoire racine du site, rendant le code inaccessible par http.
    /bin
    /config
    ...
    /vendor
    /webroot

Ainsi le répertoire webroot contient les fichiers web : styles, javascript, images, etc.
Un hébergeur comme OVH permet de publier un niveau plus haut que la racine par défaut /www.
CakePHP détectera automatiquement son niveau d'_enfouissement_. Toutefois, concernant le dossier web, il sera plus facile d'utiliser le dossier existant "www" plutôt que de configurer le serveur pour utiliser "webroot" à la place.

Pour dire à CakePHP d'utiliser "www" à la place de "webroot", il faut agir dans deux fichiers :

## /config/paths.php ##

Changer la valeur de la constante WEB_ROOT :

`define('WWW_ROOT', ROOT . DS . 'www' . DS);`

## /config/app.php ##

Changer l'index webroot :

    'App' => [
            ...
            'webroot' => 'www',
