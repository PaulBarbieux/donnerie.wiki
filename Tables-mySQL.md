#Création des tables

Le site ne crée pas lui-même les tables qu'il utilise.
Voici les scripts pour créer sa base de données.

## users

`CREATE TABLE IF NOT EXISTS users (`
  ``id` int(11) NOT NULL AUTO_INCREMENT,`
  `alias varchar(32) NOT NULL,`
  `username varchar(255) NOT NULL,`
  ``password` varchar(255) NOT NULL,`
  ``role` varchar(20) NOT NULL DEFAULT 'user',`
  `street varchar(255) NOT NULL,`
  ``language` varchar(5) NOT NULL DEFAULT 'fr',`
  ``status` varchar(255) DEFAULT NULL,`
  `created datetime DEFAULT NULL,`
  `modified datetime DEFAULT NULL,`
  `PRIMARY KEY (`id`),`
  `UNIQUE KEY alias (alias)`
`) ENGINE=MyISAM  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;`

#items

`CREATE TABLE IF NOT EXISTS items (`
  ``id` int(11) NOT NULL AUTO_INCREMENT,`
  ``type` char(1) NOT NULL DEFAULT 'd',`
  `title varchar(64) NOT NULL,`
  `description text NOT NULL,`
  `state varchar(16) NOT NULL,`
  `category_id int(11) NOT NULL,`
  `image_1_url varchar(255) DEFAULT NULL,`
  `image_2_url varchar(255) DEFAULT NULL,`
  `image_3_url varchar(255) DEFAULT NULL,`
  `user_id int(11) NOT NULL,`
  `created datetime NOT NULL,`
  `modified datetime NOT NULL,`
  `PRIMARY KEY (`id`),`
  `UNIQUE KEY `id` (`id`),`
  `KEY user_key (user_id)`
`) ENGINE=MyISAM  DEFAULT CHARSET=utf8;`

#categories

`CREATE TABLE IF NOT EXISTS categories (`
  ``id` int(11) NOT NULL AUTO_INCREMENT,`
  `title_fr varchar(64) NOT NULL,`
  `description_fr text,`
  `title_nl varchar(64) DEFAULT NULL,`
  `description_nl text,`
  `created datetime DEFAULT NULL,`
  `modified datetime DEFAULT NULL,`
  `PRIMARY KEY (`id`)`
`) ENGINE=MyISAM  DEFAULT CHARSET=utf8 ;`

#streets

`CREATE TABLE IF NOT EXISTS streets (`
  ``id` int(11) NOT NULL AUTO_INCREMENT,`
  `name_fr varchar(256) NOT NULL,`
  `name_nl varchar(256) DEFAULT NULL,`
  `created datetime DEFAULT NULL,`
  `modified datetime DEFAULT NULL,`
  `PRIMARY KEY (`id`)`
`) ENGINE=MyISAM  DEFAULT CHARSET=utf8;`

