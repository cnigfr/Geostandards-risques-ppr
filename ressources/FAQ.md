# FAQ Standard PPR

Cette page rassemble quelques indications pratiques relatives au standard et l'utilisation des ressources associées.

* [Utilisation des gabarits GeoPackage](#utilisation-des-gabarits-geopackage)
  * [Personnalisation des gabarits pour constituer un PPR](#personnalisation-des-gabarits-pour-constituer-un-ppr)
    * [Méthode 1 : Modification dans le code SQL](#méthode-1--modification-dans-le-code-sql)
    * [Méthode 2 : En utilisant QGiS](#méthode-2--en-utilisant-qgis)
  * [Utilisation des gabarits dans QGiS](#utilisation-des-gabarits-dans-qgis)
* [Conversion COVADIS PPR vers nouveau standard](#conversion-covadis-ppr-vers-nouveau-standard)
* [Erreurs du validateur](#erreurs-du-validateur)
  * [Messages relatifs au formatage des fichiers / tables](#messages-relatifs-au-formatage-des-fichiers--tables)
  * [Erreurs de nommage d'attribut](#erreurs-de-nommage-dattribut)
  * [Erreurs de remplissage d'attribut](#erreurs-de-remplissage-dattribut)
  * [Erreurs sur les géométries](#erreurs-sur-les-géométries)

## Utilisation des gabarits GeoPackage

### Personnalisation des gabarits pour constituer un PPR

Les gabarits proposés au format GeoPackage contiennent l'ensemble des tables décrites par le standard et avec un nommage générique :

* pour le nom du gabarit : [prefixeppr]-[code-epsg-territoire].gpkg
* pour les noms de table : \[prefixeppr\]\_nom_de_la_table\_\[suffixe-eventuel-codalea\]\_\[suffixe-type-de- geometrie\]

Pour créer le fichier PPR et les tables souhaitées qu'il va contenir, il convient donc de personnaliser le gabarit en :

1. renommant le fichier à l'aide de l'identifiant GASPAR du PPR comme indiqué [ici](../standard/Document.md#nom-du-fichier-de-livraison) dans le standard ;
2. supprimant les tables qui ne seront pas nécessaire pour le PPR concerné ;
3. renommant les tables qui seront utilisés par le PPR concerné à l'aide du code GASPAR et du code aléa si besoin comme indiqué [ici](../standard/Document.md#nomenclature-des-tables) dans le standard
4. Pour les PPR multi aléas, il pourra aussi être nécessaire de dupliquer certaines tables ayant un suffixe \[codealea\] des gabarits.

Si le renommage du fichier gabarit est facilement réalisable, le renommage et la duplication des tables est plus délicat si l'on veut conserver l'intégrité du fichier GeoPackage et les relations entre tables. On expose ici deux méthodes pour le faire, à privilégier selon l'outillage et les connaissances techniques dont on dispose : (1) directement dans le fichier SQL de création des gabarits ou (2) en utilisant QGiS.

A noter qu'il peut être possible de faire autrement, mais cela n'a pas été testé.

#### Méthode 1 : Modification dans le code SQL

C'est la méthode à privilégier si vous êtes à l'aise en SQL et avez la possibilité de faire tourner le [script de génération des gabarits](./gabarits/genGabarits.sh) qui est sur le github.

Pour cela, la méthode générale est la suivante :

1. clonez le dépot github sur votre machine
2. dans la copie locale du dépot rendez vous dans le répertoire `./ressources/gabarits`
3. ouvrez le fichier [prefixeppr.sql](./gabarits/prefixeppr.sql) qui est le script qui génère toutes les tables des gabarits.
   1. recherchez/remplacez "prefixeppr" par le prefixe de votre PPR ;
   2. supprimez les blocs de code qui créent les tables (et les insère dans les tables gpkg_content et gpkg_geometry_columns) dont vous n'avez pas besoin.
   3. Dupliquez les blocs de code des tables que vous avez besoin de dupliquer (tables d'aléas) et remplacez le suffixe `codealea` par le code alea gaspar correspondant au type d'aléa que vous avez à décrire (112, 117, ...)
4. Une fois le fichier modifié, lancez le script [genGabarits.sh](./gabarits/genGabarits.sh). Celui-ci devrait générer les gabarits GeoPackage avec les noms et les tables que vous avez conservés dans les répertoires 2154, 2972, etc... correspondant au code EPSG du territoire français associé. NB : cette opération nécessite l'installation d'un client bash ([Git bash](https://about.gitlab.com/fr-fr/blog/git-bash/) par exemple) et de [sqlite3](https://sqlite.org/).
5. Prenez le fichier gabarit correspondant au territoire qui vous concerne, renommez le et utilisez le !

#### Méthode 2 : En utilisant QGiS

Si vous avez des difficultés à mettre en oeuvre la méthode précédente, vous pouvez manipuler les tables du gabarit à l'aide de QGiS.

Ce qui suit a été testé avec QGiS v3.44, il conviendra le cas échéant d'adapter les instructions en fonction de la version utilisée.

1. Téléchargez le gabarit qui correspondant à votre territoire depuis le [dépôt Github](./gabarits/) ;
2. Renommez le fichier en fonction du code GASPAR de votre PPR ;
3. Chargez le dans QGiS (drag n drop par exemple) ; sélectionnez toutes les couches proposées et ajoutez les au projet ;

La difficulté avec QGiS est que la manipulation des couches (renommage, copie, suppression) dans le gestionnaire de couches ne modifie pas le fichier GeoPackage sous-jacent (et inversement). Par ailleurs, les contraintes et les relations existantes entre tables (clés étrangères) seront perdues lorsqu'on renomme les tables (cf. [Utilisation des gabarits dans QGiS](#utilisation-des-gabarits-dans-qgis)). La mise à jour des tables de métadonnées du fichier GeoPackage (gpkg_contents, etc...) n'est pas forcément assurée si on ne fait pas attention et le fichier GeoPackage résultant risque d'être incohérent au final. L'outil "Base de données / Gestionnaire BD..." de QGiS permet de réaliser certaines opérations correctement de ce point de vue.

![alt text](./images/db-manager.png)

Je n'ai pas trouvé de méthode plus simple avec QGiS. Si vous en avez n'hésitez pas à l'indiquer en PR ou Issue dans le github pour l'intégrer ici.

4. Avec le Gestionnaire BD, dépliez la partie GeoPackage/nom-gabarit.gpkg et vous retrouvez l'ensemble des tables du fichier. C'est ici que vous allez pouvoir les manipuler de façon pérenne dans le fichier.

![alt text](./images/db-manager-geopackage.png)

   1. **Supprimer une table** : clic droit sur le nom de la table sélectionnez "Effacer..."

   ![alt text](./images/db-manager-effacer.png)

   Cette opération retire bien la table du fichier GeoPackage et la déréférence des tables de métadonnées de GeoPackage.

   **NB** : cette opération ne supprime pas la couche du gestionnaire de couches QGiS. Vous allez devoir aussi la supprimer de ce dernier avec un clic droit > "Supprimer la couche".

   2. **Renommer une table** : clic droit sur le nom de la table sélectionnez "Renommer..." et saisissez le nom de la table.

   Cette opération renomme bien la table du fichier GeoPackage et référence bien le nouveau nom dans les tables de métadonnées de GeoPackage.

   **NB** : cette opération ne renomme pas la couche correspondante dans le gestionnaire de couche. Pour cela, il faut faire à nouveau clic droit > "Ajouter au canevas" pour la couche renommée apparaisse dans le gestionnaire de couche. Ensuite, dans ce dernier, vous devrez supprimer la couche portant encore l'ancien nom avec un clic droit > "Supprimer la couche".

   **NB** : après cette opération, **les relations et contraintes existantes entre la table modifiée et les autres tables du gabarit sont perdues** : la saisie d'entités dans la nouvelle table ne bénéficiera plus de ces contraintes (par exemple choix de valeurs parmi celles déjà présentes dans les tables liées : par exemple table d'énumération).

5. **Dupliquer et renommer une table**" : cette opération nécessite de revenir d'abord au gestionnaire de couches de QGiS.

   1. Dans le gestionnaire de couche : clic droit et choisissez "Dupliquer la couche"
   ![alt text](./images/dupliquer-couche.png)

   2. Pour pérenniser la couche qui a été créée dans le gestionnaire de couches il vous faut l'enregistrer dans le fichier geopackage. Pour cela : clic droit, choisissez "Exporter... > Sauvegarder les Entités sous..."
   ![alt text](./images/sauvegarder-sous.png)

   3. Dans la boite de dialogue qui apparaît, sélectionnez le fichier GeoPackage du gabarit pour y enregistrer la nouvelle couche. A priori il n'y a rien d'autre à modifier dans les options proposées. Cliquez sur OK.
   ![alt text](./images/bdd-enregistrer.png)

   Vous pouvez ensuite retourner dans le gestionnaire de bases de donnés de QGiS pour renommer la table dans le GeoPackage (cf. étapes précédentes).

   **NB** : Ici aussi, après cette opération, **les relations et contraintes existantes entre la couche dupliquée et les autres tables du gabarit sont perdues** : la saisie d'entités dans la nouvelle table ne bénéficiera plus de ces contraintes (par exemple choix de valeurs parmi celles déjà présentes dans les tables liées : par exemple table d'énumération).

### Utilisation des gabarits dans QGiS

Ls gabarits fournis implémentent les liens entre les tables sous forme de clés étrangères. Dans QGiS (mais certainement dans d'autres SIG), ces relations existantes entre tables implémentées dans le gabarit vont imposer un certain ordre pour la saisie :

Presque toutes les tables ont un lien via la clef étrangère `codeProcedure` avec la table `procedure`, il faut en premier saisir
une entité dans la table procedure avec un codeProcedure que vous pourrez saisir sans difficulté.

![alt text](./images/saisie-procedure.png)

Ensuite, la saisie des autres entités fonctionnera car la valeur de codeProcedure de la table Procedure sera proposée, ce qui permettra de faire le lien.

![alt text](./images/fk-procedure.png)

Cela peut apparaître contraignant mais cela permet de conserver le contrôle de cette contrainte lors de la saisie.

Par ailleurs les gabarits comprennent les tables d’énumérations, avec les liens de clefs étrangères des champs énumérés vers ces tables, ce qui facilite la saisie des valeurs énumérées depuis les tables de gabarits.

**NB** : Ces facilités de saisie inhérentes aux contraintes implémentées dans les gabarits sont perdues dès lors que l'on renomme les couches du gabarits dans QGiS (cf. [Personnalisation des gabarits > méthode 2 en utilisant QGiS](#méthode-2--en-utilisant-qgis)). Si on veut les conserver, il convient : soit de les renommer en amont directement dans le code SQL de génération du gabarit (cf. [Personnalisation des gabarits > méthode 1 : modification dans le code SQL](#méthode-1--modification-dans-le-code-sql)), soit d'utiliser les couches du gabarit telles quelles pour saisir les entités, puis exporter les entités dans une couche du GeoPackage portant le nom final.

## Conversion COVADIS PPR vers nouveau standard

### Existe-t-il des outils pour convertir des anciens PPR vers le nouveau standard ?

Il n'existe pas d'outil sur étagère permettant de faire la conversion de données PPR conformes au standard COVADIS vers le nouveau standard CNIG PPR.

Cependant :

* Des règles de correspondances entre les deux standards sont documentées dans [l'annexe A du nouveau standard](https://github.com/cnigfr/Geostandards-risques-ppr/blob/master/standard/Document.md#annexe-a---correspondances-avec-les-standards-covadis-ppr-n-et-t) ;
* Des bouts de code (SQL) ou benchmark FME, élaborés lors de la conception du nouveau standard sont disponibles sur le [github du GT Risques](https://github.com/cnigfr/Geostandards-Risques/tree/main/ressources/traduction). Ils sont expérimentaux et nécessitent une adaptation pour être réutilisés.

## Erreurs du validateur

Cette partie présente quelques erreurs ou avertissements classiques levées par le validateur et propose des clefs d'interprétation.

Une documentation pour l'utilisation du validateur PPR mais aussi pour d'autres standards est accessible sur la page du validateur : https://demo-validator.ign.fr/doc/validateur-aide.pdf 

### Messages relatifs au formatage des fichiers / tables

#### Dataset must be in a compressed [.zip] file

![alt text](./images/error-no-zip.png)

Les données doivent être systématiquement transmises au format zip. Même s'il s'agit d'un fichier GeoPackage, celui-ci doit être zippé. Cette erreur est détectée dès le chargement du fichier.

#### Le fichier 'XXX' est mal nommé ou n'est pas prévu dans le standard

![alt text](./images/warn-file-unexpected.png)

Cet avertissement peut intervenir pour différentes raisons :

1. si vous avez tenté une validation d'un fichier GeoPackage (zippé) avec le validateur Shapefile. Vérifiez le paramétrage du validateur lors de l'envoi.

Si c'est le cas, au final, le validateur ne trouvera pas les tables minimales obligatoires et lèvera aussi ce genre d'erreurs :

![alt text](./images/error-file-missing-mandat.png)

Et finira par cette erreur :

![alt text](./images/error-no-spatial-data.png)

NB : si vous faites l'inverse (validation d'un Shapefile avec le validateur GeoPackage), vous aurez un avertissement équivalent : "Le répertoire 'XXX' est mal nommé ou n'est pas prévu dans le standard", suivi d'une erreur finale de ce type :

![alt text](./images/error-gpkg-missing.png)

2. Si vous avez effectivement mal nommé le fichier (en validation Shapefile) ou la table (en validation GeoPackage).

![alt text](./images/warn-file-unexpected-table.png)

Dans ce cas, là ce message sera aussi accompagné d'un autre (erreur ou avertissement selon son caractère obligatoire ou non) signalant l'absence du fichier/table attendu(e) en question.

![alt text](./images/error-file-missing-mandat.png)

#### La table obligatoire 'xxx' est absente du du fichier

![alt text](./images/error-multitable-missing-mandatory.png)

Cette erreur intervient en validation GeoPackage et indique l'absence d'une table dont la présence est obligatoire dans la livraison.

Pour corriger cette erreur :

* soit la table est présente mais est mal nommée. Dans ce cas là cette table mal nommée devrait lever aussi un avertissement de ce type : "La table 'xxx' n'est pas prévue dans le modèle de validation."

![alt text](./images/warn-multitable-unexpected.png)

il vous suffit de la renommer conformément aux [nomenclatures définies dans le standard](../standard/Document.md#nomenclature-des-tables).

* soit la table est effectivement absente et vous devez l'implémenter dans la livraison.

NB : il existe un message (information) équivalent lorsqu'une table non obligatoire est absente de la livraison : "La table optionnelle 'xxx' est absente du fichier".

![alt text](./images/info-multitable-missing-recommended.png)

Ce message n'est pas bloquant. Il convient cependant de vérifier que cette absence est bien justifiée : notamment que la table n'est pas mal nommée par ailleurs.

### Erreurs de nommage d'attribut

#### L'attribut obligatoire 'xxx' n'est pas présent dans le fichier 'yyy.gpkg#zzz'

![alt text](./images/error-table-missing-attribute.png)

Ce message d'erreur bloquant indique que la table 'zzz' ne comporte pas un des attributs obligatoires ('xxx') spécifiés par le standard.

* Soit c'est un oubli et vous devez rajouter cette colonne à la table.

* Soit l'attribut existe et est nommé autrement. Dans ce cas, il doit y avoir un autre message (avertissement) du type : "L'attribut 'xxx' n'est pas prévu dans le standard." et il vous suffit de le renommer dans votre table.

![alt text](./images/warn-table-unexpected-attribute.png)

### Erreurs de remplissage d'attribut

#### Une valeur vide n'est pas autorisée pour ce champ.

![alt text](./images/error-attribute-unexpected-null.png)

Ce message d'erreur est levé lorsqu'un attribut a valeur nulle interdite n'a pas été renseigné dans les données.

Le nom de la table concernée es indiqué dans la colonne "Fichier/table" de l'erreur dans le rapport de validation, le nom de l'attribut concerné dans la colonne "Attribut" et le rang de l'objet dans la table dans la colonne "ID objet".

Vous devez saisir une valeur pour l'objet.

#### La valeur renseignée (xx) ne correspond pas à une valeur autorisée (yy,zz, ...)

![alt text](./images/error-attribute-unexpected-value.png)

Ce message d'erreur est levé lorsqu'une valeur d'attribut ne correspond pas au domaine de valeurs spécifié dans le standard (valeur énumérée). Le nom de l'attribut correspondant est indiqué dans la colonne "Attribut" et l'identifiant de l'objet concerné dans la colonne "ID objet" (celui-ci correspond à son rang dans la table : la valeur du "fid" si on est en GeoPackage).

#### La référence t1.xxx n'est pas validée. Le champ t2.xxx ne prend pas la valeur 'yyy'.

![alt text](./images/error-attribute-reference-not-found.png)

Cette erreur intervient lorsque la valeur ('yyy') d'un attribut de type clé étrangère (t1.xxx) n'a pas de valeur correspondante pour l'attribut correspondant dans la table vers laquelle il pointe (t2).

Vous devez vérifier que toutes les valeurs d'attribut pour ce champ correspondent à une valeur présente dans la table t2 pour l'attribut correspondant.

### Erreurs sur les géométries

#### La géométrie de l'objet n'est pas topologiquement correcte. Un contour intérieur (trou) ou extérieur s'auto-intersecte ou intersecte un autre contour du même polygone (RING_SELF_INTERSECTION, SELF_INTERSECTION)

![alt text](./images/error-geometry-invalid.png)

Cela signifie que la géométrie d'un des objets de la couche ne respecte pas les [règles du standard](../standard/Document.md#validité-des-géométries).

Dans l'exemple suivant, il s'agit d'un contour de polygone en papillon :

![alt text](./images/geom-papillon.png)

Dans QGiS l'outil "Vecteur > vérifier les géométries" permet de détecter cette erreur.

![alt text](./images/qgis-verifier-geom.png)

Et l'outil "Réparer les géométries" vous permet de corriger l'erreur.

![alt text](./images/qgis-reparer-geom.png)

![alt text](./images/geom-papillon-ok.png)

#### La géométrie est trop petite. Aire d'un polygone xx m² < 25 m².

![alt text](./images/error-attribute-geometry-min-size.png)

Cette erreur est levée lorsque des objets surfaciques d'aire inférieure au seuil de rejet (25m2) sont identifiés. Ces géométries sont insignifiantes vis à vis de l'échelle d'application du standard PPR et l'objet correspondant doit donc être supprimé. Cf. image ci-dessous avec de tels petits polygones en superposition de l'orthophotographie à l'échelle 1:700.

![alt text](./images/ortho-petit-polygone.png)

Vous pouvez sélectionner les entités qui sont en dessous du seuil à partir de la table attributaire avec le sélecteur par expression :

> $area < 25

Cliquez sur sélectionner les entités

![alt text](./images/qgis-select-area-minus25.png)

Basculez en mode édition et sélectionnez "Supprimer les entités sélectionnées" (corbeille rouge).

![alt text](./images/qgis-suppr-entite-select.png)

