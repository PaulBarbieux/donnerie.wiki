Voici les adaptations à faire pour personnaliser le site par rapport à la commune concernée. Cette partie est moins technique que la Configuration, et peut être faite, avec prudence toutefois, par des personnes moins versées dans les connaissances web.

# Référence à la commune dans les textes

La commune est écrite "en dur" dans certaines pages du site, facilement modifiables avec un éditeur HTML voire le Notepad de Windows.

## \src\Template\Users\login.cpt

Il s'agit de la page de connexion. Le nom de la commune est donnée dans les dernières lignes. Il faut les remplacer, dans les deux langues. Vous pouvez adapter les phrases, bien entendu.

## \src\Template\Pages\intro.cpt

Il s'agit de la page expliquant le principe de la donnerie (Info > Introduction). On y trouve le nom de la commune, à modifier dans les deux langues. Toutes les phrases peuvent être modifiées, bien entendu.

# Logo

Le logo apparaissant à gauche dans l'entête porte toujours le même nom. Ce sont deux fichiers PNG se trouvant dans /www/img/ (ou /webroot/img/, suivant l'installation du site) :
* donnerie-logo-fr.png
* donnerie-logo-nl.png

Ce logo devrait respecter les caractéristiques suivantes :
* Un logo en largeur plutôt qu'en hauteur.
* Maximum 50px de haut.
* Fond transparent.
