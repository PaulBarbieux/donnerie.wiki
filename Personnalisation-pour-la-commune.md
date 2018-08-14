Voici les adaptations à faire pour personnaliser le site par rapport à la commune concernée. Cette partie est moins technique que la Configuration, et peut être faite, avec prudence toutefois, par des personnes sans connaissance informatique.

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

# Couleurs et sets de caractères (css)

Les couleurs, le type de caractères, leurs tailles, etc, font l'objet d'un fichier des styles : /www/css/**branding.css** (ou /webroot/css/)

Ce fichier devrait être traité par une personne connaissant les styles HTML.

# Image de fond

L'image de fond est précisé dans le fichier des styles **branding.css**.
Il existe plusieurs images de fond dans /www/img/ (ou /webroot/img/) : ce sont les images de nom bg-...png.

Vous avez la liberté de créer votre propre image de fond, de la placer dans ce dossier d'images et de la référencer via le fichier des styles.

# Images de substitution

Deux images sont utilisées par défaut pour les annonces sans images. Elles se trouvent aussi dans le dossier /img/ :
* item-d-no-image.jpg (annonce Je donne)
* item-r-no-image.jpg (annonce Je cherche)

Vous pouvez les remplacer par vos propres images, en suivant ces conseils :
1. Ce sont les images qui reviendront le plus souvent : éviter des images fortes en couleur, car on ne verrait que elles !
2. Les images en longueur (format paysage) se prêtent mieux au design du site que les images verticales (format portrait).
3. Une taille de 400px x 300px est idéale.

# Sponsors (pied de page)

Le pied de page présente les soutiens au site. On y troue au moins le logo de la commune, et on peut en place d'autres.

Il faut alors modifier le code de \src\Template\Element\ **footer.cpt** .
Cette modification est assez technique et doit être faite par une personne familiarisées avec le code HTML. Il faut s'inspirer du "sponsor" s'y trouvant déjà pour créer les autres.

Attention si vous en mettez beaucoup : sur un petit écran, les logos se mettront l'un en-dessous de l'autre, et le pied de page pourrait alors déborder sur les annonces. Des ajustements seraient alors nécessaires dans les styles : un travail de spécialiste...