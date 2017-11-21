Deux fichiers PHP doivent être personnalisés...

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
			'sender' => 'donerie@paperjam.be',
			'replyTo' => 'donnerie@paperjam.be',
            'charset' => 'utf-8',
            'headerCharset' => 'utf-8',
			'emailFormat' => 'html'
        ]
    ],

## Source de données

Donnez les informations de connections à la base de données. Vous ne devriez changer que les username, password et databse :

    'Datasources' => [
        'default' => [
            ...
            'username' => 'nom d’utilsateur',
            'password' => 'mot de passe',
            'database' => 'nom de base de données',
            ...
