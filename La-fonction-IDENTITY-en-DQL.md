La fonction **IDENTITY** dans doctrine permet de retrouver la définition d'une clé étrangère dans une requête en DQL.

Par exemple, on a 2 entités Result et Game. 
Dans Result on a une relation ManyToOne (game) vers l'entité Game et dans Game on a une relation OneToMany (gameResults) vers Result.

Ici la clé étrangère se trouve dans Result puisqu'il l'entité est la propriétaire de la relation.

La requête ci-dessous ne fonctionnera pas 

`SELECT g.game AS game_id FROM Result g WHERE g.id = ?0 `


_Exemple_

`SELECT IDENTITY(g.Game) AS game_id FROM Result g WHERE g.id = ?0 `