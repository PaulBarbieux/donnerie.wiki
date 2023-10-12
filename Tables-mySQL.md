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
      status int(2) NOT NULL DEFAULT 0,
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
    ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

## parameters

    CREATE TABLE parameters (
      id int(11) NOT NULL AUTO_INCREMENT,
      name varchar(32) NOT NULL,
      value varchar(512) NOT NULL,
      created datetime NOT NULL,
      modified datetime NOT NULL,
      PRIMARY KEY (id),
      UNIQUE KEY name (name)
    ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

# Données (dimensions)

Les tables **categories** et **streets** sont des tables de dimensions, qui doivent être pré-remplies. Elles peuvent l'être par l'écran d'administration sur le site. Néanmoins, encoder les valeurs à la main peut être long et fastidieux...

## Catégories

Voici les catégories qui peuvent être chargées dans la table **categories**.


INSERT INTO categories (title_fr, description_fr, title_nl, description_nl, created, modified) VALUES ("Multimedia & informatique", "Télévisions, ordinateurs, lecteurs de musique, appareils photo, caméras, enregistreurs...", "Multimedia & informatica", "Televisies, computers, mp3, fototoestellen, camera's,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Electroménager", "Appareils de cuisine, de nettoyage, de soins, téléphones...", "Elektronische huishoudapparatuur", "Keukenapparaten, poets- en verzorgingsapparaten, telefoons,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Vêtements & accessoires", "Manteau, pull, pantalon, couture, accessoires, ...", "Kledij & accessoires", "Jassen, pulls, broeken, jurken, accessoires,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Jeux", "Jeux de sociétés, consoles, jouets", "Speelgoed", "Gezelschapspelen, spelconsoles, games", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Bricolage & construction", "Outillage, sanitaires, éléments de construction, électricité, plomberie", "Doe-het-zelf & bouw", "Gereedschap, sanitair, bouwmateriaal, elektriciteit, loodgieterij", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Art & artisanat", "Peintures, sculptures, gravures, photos, collections...", "Kunst & ambachten", "Schilderijen, sculpturen, foto's, collecties,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Sports & voyages", "Accessoires de sports, vêtements, chaussures, valises, sacs à dos, camping...", "Sport- & reisgerief", "Sportgerief, -kledij, -schoenen, koffers, rugzakken, campinggerief,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Jardin", "Accessoires, plantes, outillage, meubles", "Tuin", "Accessoires, planten, tuingerief, tuinmeubels", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Meubles & décoration", "Meubles, tapis, lampes, décorations...", "Meubels & decoratie", "Meubels, tapijten, lampen, decoratie,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Loisirs", "Livres, BDs, CDs, DVDs...", "Vrije tijd", "Boeken, strips, cd's, dvd's,...", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP), ("Etudes & bureau", "Matériel scolaire, cahiers, classeurs, bics, lattes, ...", "Studie- & bureaumateriaal", "Schoolgerief, schriften, klasseermappen, pennen, latten,... ", CURRENT_TIMESTAMP, CURRENT_TIMESTAMP);

## Rues

La table **streets** doit contenir les rues du quartier ou de la commune. On peut avoir quelques centaines de rues : il est conseillé d'écrire un script pour les injecter dans la table.

Mais où trouver les rues de sa commune ?
Je n'ai pas trouvé de solution valable pour toutes les communes de Belgique. Alors il faut chercher sur le web...

Pour les communes de Bruxelles, ce site semble valable : [www.ebru.be](http://www.ebru.be)
Voici les [rues pour Jette](http://www.ebru.be/Streets/streets1090/bruxelles-1090-toutes-les-rues.html).
J'ai alors construit un script SQL au départ du code HTML de la page...

# Administrateur

Des écrans d'administration sont disponibles aux utilisateurs élus en administrateur.

Comme seul un adminsitrateur... peut élire d'autres administrateurs, il faut élire ce premier administrateur comme suit : 
1. créer un compte comme n'importe quel utilisateur du site (et suivre la procédure avec l'email envoyé, le lien de confirmation...);
2. dans l'interface d'administration des tables (PHPmyAdmin), dans la tables **users**, mettre "admin" dans la zone **role**.

On pourrait insérer manuellement ce premier administrateur, mais attention : le mot de passe doit être encrypté.