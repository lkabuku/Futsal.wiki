* Génération d'un bundle : 
`php app/console generate:bundle --namespace=UserBundle`

* Génération d'une entité : 
`php app/console doctrine:generate:entity`

* Génération des getters et setters de l'entité :
`php app/console doctrine:generate:entities FutsalTournamentBundle --no-backup`

* Génération d'un type de formulaire :
`php app/console generate:doctrine:form FutsalUserBundle:User`

* Génération d'entités à partir de table(s) existante(s)
`php app/console doctrine:mapping:convert xml ./src/Futsal/UserBundle/Resources/config/doctrine/metadata/orm --from-database --force`

* Production de l'entité et passage en annotation
`php app/console doctrine:mapping:import FutsalUserBundle annotation --force`

* Chargement de data fixtures
`php app/console doctrine:fixtures:load`