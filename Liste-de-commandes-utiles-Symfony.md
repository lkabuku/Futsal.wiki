* Génération d'un bundle : 
`php app/console generate:bundle --namespace=UserBundle`

* Génération d'une entité : 
`php app/console doctrine:generate:entity`

* Génération d'un type de formulaire :
`php app/console generate:doctrine:form FutsalUserBundle:User`

* Génération d'entités à partir de table(s) existante(s)
`php app/console doctrine:mapping:convert xml ./src/Nexity/UserBundle/Resources/config/doctrine/metadata/orm --from-database --force`
