Quelques modifications doivent être apportées dans les fichiers de configuration...

# /config/app.php

Dans le dossier /config/ se trouve **app.default.php**. Renommez-le (ou faites une copie) en app.php. Puis modifiez-le comme suit :

## Mode debug désactivé
Vérifiez que le mode debug est désactivé :
`'debug' => filter_var(env('DEBUG', false), FILTER_VALIDATE_BOOLEAN),`

## Configuration de l’email
La classe de transport doit être définie. Par exemple, chez one.com cette configuration suffit :

    'EmailTransport' => [
        'default' => [
            'className' => 'Mail'
        ]
    ],

Définissez le profil d’envoi. Par exemple, voici celui du site de test :

    'Email' => [
        'default' => [
            'transport' => 'default',
			'from' => 'donnerie@paperjam.be',
			'sender' => 'donnerie@paperjam.be',
			'replyTo' => 'donnerie@paperjam.be',
            'charset' => 'utf-8',
            'headerCharset' => 'utf-8',
			'emailFormat' => 'html'
        ]
    ],

## Source de données

Donnez les informations de connections à la base de données. Vous ne devriez changer que les username, password et database :

    'Datasources' => [
        'default' => [
            ...
            'username' => 'nom d’utilsateur',
            'password' => 'mot de passe',
            'database' => 'nom de base de données',
            ...

# /config/bootstrap.php

On trouve dans ce fichier quelques ajustements pour le site.

Dans les 200 premières lignes on trouve des paramètres CakePHP, bien documentés, que les experts pourront modifier à leur guise…

Ensuite viennent des fonctions susceptibles d’être appelées à tous les niveaux du site.
Viennent enfin quelques constantes PHP qui nous intéressent :
* SITE_NAME_FR : nom générique du site en français.
* SITE_NAME_NL : nom générique du site en néerlandais.
* HOME_INFINITE_SCROLL : à vrai si la pagination doit être remplacé par un _infinite scroll_.
* EMAIL_ADMIN : l’email de l’administrateur qui recevra toutes les notifications. Sera obsolète quand les emails seront cherchés dans la table des users.
* HOME_LIMIT_ITEMS : nombre d’annonce sur la page d’accueil. Joue sur la pagination. Il est intéressant de diminuer ce chiffre si peu d’annonces sont publiées par jour, et de l’augmenter dans le cas contraire (afin d’éviter que des annonces récentes se trouvent trop vite en deuxième page).
* HOME_TRUNCATE_TEXT : nombre de lettres au-delà duquel le texte d’annonce est tronqué. En augmentant cette limite, les hauteurs d’annonces vont fortement varier, dû aux longueurs des textes très variables.

# Dossier racine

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

Changer la valeur de la constante WWW_ROOT :

`define('WWW_ROOT', ROOT . DS . 'www' . DS);`

## /config/app.php ##

Changer l'index webroot :

    'App' => [
            ...
            'webroot' => 'www',

## /index.php ##

Cette page est appelée quand le dossier _webroot_ n'est pas la racine. Il faut modifier le require :

`require 'www' . DIRECTORY_SEPARATOR . 'index.php';`

# https

Si le site doit fonctionner en https (ce qui est toujours le cas, mais ce n'est pas obligé), les URL doivent être redirigées vers le https, en modifier le .htaccess se trouvant dans le web root (/webroot/ ou /www/).
Comme ceci : 

    <IfModule mod_rewrite.c>
        RewriteEngine On

	    #Rewrite everything to https
        RewriteCond %{HTTPS} !=on
        RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^ index.php [L]
    </IfModule>