# Création des tables

Le site ne crée pas lui-même les tables qu'il utilise.
Voici les scripts pour créer sa base de données.

Tout ce qui est expliqué ici se fait dans l'écran d'administration de mySql (dans phpMyAdmin par exemple).

## users

    CREATE TABLE IF NOT EXISTS users (
      id int(11) NOT NULL AUTO_INCREMENT,
      alias varchar(32) NOT NULL,
      username varchar(255) NOT NULL,
      password varchar(255) NOT NULL,
      role varchar(20) NOT NULL DEFAULT 'user',
      street varchar(255) NOT NULL,
      language varchar(5) NOT NULL DEFAULT 'fr',
      status varchar(255) DEFAULT NULL,
      created datetime DEFAULT NULL,
      modified datetime DEFAULT NULL,
      PRIMARY KEY (id),
      UNIQUE KEY alias (alias)
    ) ENGINE=MyISAM  DEFAULT CHARSET=utf8;

## items

    CREATE TABLE IF NOT EXISTS items (
      id int(11) NOT NULL AUTO_INCREMENT,
      type char(1) NOT NULL DEFAULT 'd',
      title varchar(64) NOT NULL,
      description text NOT NULL,
      state varchar(16) NOT NULL,
      category_id int(11) NOT NULL,
      image_1_url varchar(255) DEFAULT NULL,
      image_2_url varchar(255) DEFAULT NULL,
      image_3_url varchar(255) DEFAULT NULL,
      user_id int(11) NOT NULL,
      created datetime NOT NULL,
      modified datetime NOT NULL,
      PRIMARY KEY (`id`),
      UNIQUE KEY `id` (`id`),
      KEY user_key (user_id)
    ) ENGINE=MyISAM  DEFAULT CHARSET=utf8;

## categories

    CREATE TABLE IF NOT EXISTS categories (
      id int(11) NOT NULL AUTO_INCREMENT,
      title_fr varchar(64) NOT NULL,
      description_fr text,
      title_nl varchar(64) DEFAULT NULL,
      description_nl text,
      created datetime DEFAULT NULL,
      modified datetime DEFAULT NULL,
      PRIMARY KEY (`id`)
    ) ENGINE=MyISAM  DEFAULT CHARSET=utf8;

## streets

    CREATE TABLE IF NOT EXISTS streets (
      id int(11) NOT NULL AUTO_INCREMENT,
      name_fr varchar(256) NOT NULL,
      name_nl varchar(256) DEFAULT NULL,
      created datetime DEFAULT NULL,
      modified datetime DEFAULT NULL,
      PRIMARY KEY (`id`)
    ) ENGINE=MyISAM  DEFAULT CHARSET=utf8;

## stats

    CREATE TABLE stats (
      id int(11) NOT NULL,
      user_id int(11) NOT NULL,
      item_id int(11) NOT NULL,
      contacts int(4) NOT NULL DEFAULT 0,
      created datetime NOT NULL,
      modified datetime NOT NULL
    ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

    ALTER TABLE stats
      ADD PRIMARY KEY (id),
      ADD UNIQUE KEY id (id),
      ADD KEY user_key (user_id),
      ADD KEY item_key (item_id),
      MODIFY id int(11) NOT NULL AUTO_INCREMENT;

Les tables suivantes sont en prévision de programmations fututures :

## banishes

    CREATE TABLE banishes (
      id int(11) NOT NULL AUTO_INCREMENT,
      username varchar(255) NOT NULL,
      reason varchar(255) NOT NULL,
      created datetime NOT NULL,
      modified datetime NOT NULL,
      PRIMARY KEY (id),
      UNIQUE KEY username (username)
    ) ENGINE=MyISAM DEFAULT CHARSET=utf8

## parameters

    CREATE TABLE parameters (
      id int(11) NOT NULL AUTO_INCREMENT,
      name varchar(32) NOT NULL,
      value varchar(512) NOT NULL,
      created datetime NOT NULL,
      modified datetime NOT NULL,
      PRIMARY KEY (id),
      UNIQUE KEY name (name)
    ) ENGINE=MyISAM DEFAULT CHARSET=utf8

# Données (dimensions)

Les tables **categories** et **streets** sont des tables de dimensions, qui doivent être pré-remplies. Elles peuvent l'être par l'écran d'administration sur le site. Néanmoins, encoder les valeurs à la main peut être long et fastidieux...

## Catégories

Voici les catégories qui peuvent être chargées dans la table **categories**.

INSERT INTO categories (id, title_fr, description_fr, title_nl, description_nl, created, modified) VALUES
(1, 'Multimedia & informatique', 'Télévisions, ordinateurs, lecteurs de musique, appareils photo, caméras, enregistreurs...', '', '', '2017-07-25 10:38:04', '2017-07-25 21:32:02'),
(2, 'Electroménager', 'Appareils de cuisine, de nettoyage, de soins, téléphones...', '', '', '2017-07-25 21:08:26', '2017-07-25 21:26:27'),
(3, 'Vêtements & accessoires', 'Manteau, pull, pantalon, couture, accessoires, ...', '', '', '2017-07-25 21:13:51', '2017-08-08 09:34:38'),
(4, 'Jeux', 'Jeux de sociétés, consoles, jouets', '', '', '2017-07-25 21:14:51', '2017-07-25 21:14:51'),
(5, 'Bricolage & construction', 'Outillage, sanitaires, éléments de construction, électricité, plomberie', '', '', '2017-07-25 21:17:44', '2017-07-25 21:17:55'),
(6, 'Art & artisanat', 'Peintures, sculptures, gravures, photos, collections...', '', '', '2017-07-25 21:21:57', '2017-07-25 21:23:59'),
(7, 'Sports & voyages', 'Accessoires de sports, vêtements, chaussures, valises, sacs à dos, camping...', '', '', '2017-07-25 21:25:08', '2017-08-08 09:40:27'),
(8, 'Jardin', 'Accessoires, plantes, outillage, meubles', '', '', '2017-07-25 21:26:59', '2017-07-25 21:27:11'),
(9, 'Meubles & décors', 'Meubles, tapis, lampes, décorations...', '', '', '2017-07-25 21:27:51', '2017-07-25 21:27:51'),
(11, 'Loisirs', 'Livres, BDs, CDs, DVDs...', '', '', '2017-07-27 20:16:04', '2017-08-08 09:35:35'),
(14, 'Etudes & bureau', 'Matériel scolaire, cahiers, classeurs, bics, lattes, ...', '', '', '2017-08-08 09:42:48', '2017-08-08 09:42:48');

## Rues

La table **streets** doit contenir les rues du quartier ou de la commune. On peut avoir quelques centaines de rues : il est conseillé d'écrire un script pour les injecter dans la table.

Mais où trouver les rues de sa commune ?
Je n'ai pas trouvé de solution valable pour toutes les communes de Belgique. Alors il faut chercher sur le web...

Pour les communes de Bruxelles, ce site semble valable : [www.ebru.be](http://www.ebru.be)
Voici les [rues pour Jette](http://www.ebru.be/Streets/streets1090/bruxelles-1090-toutes-les-rues.html).
J'ai alors construit un script SQL au départ du code HTML de la page...

# Administrateur

Des écrans d'administration sont disponibles aux utilisateurs élus en administrateur.

Comme seul un adminsitrateur... peut élire d'autres administrateurs, il est conseillé de créer un premier utilisateur dans la table **users**, ayant comme rôle la valeur "admin".

Créer cet enregistrement en mySql est le plus rapide...