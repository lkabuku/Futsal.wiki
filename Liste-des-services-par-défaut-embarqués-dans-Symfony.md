## doctrine.orm.entity_manager
Ce service est l'instance de l'EntityManager de Doctrine ORM. On l'a rapidement évoqué dans la partie sur Doctrine, l'EntityManager est bien enregistré en tant que service dans Symfony2. Ainsi, lorsque dans un contrôleur vous faites $this->getDoctrine()->getManager(), vous récupérez en réalité le service doctrine.orm.entity_manager. Ayez bien ce nom en tête, car vous aurez très souvent besoin de l'injecter dans vos propres services : il vous offre l'accès à la base de données, ce n'est pas rien !

## event_dispatcher
Ce service donne accès au gestionnaire d'évènements. Le décrire en quelques lignes serait trop réducteur, je vous propose donc d'être patients, car le prochain chapitre lui est entièrement dédié. ;)
kernel
Ce service vous donne accès au noyau de Symfony. Grâce à lui, vous pouvez localiser des bundles, récupérer le chemin de base du site, etc. Voyez le fichier Kernel.php pour connaître toutes les possibilités. Nous nous en servirons très peu en réalité.

## logger
Ce service gère les logs de votre application. Grâce à lui, vous pouvez utiliser des fichiers de logs très simplement. Symfony utilise la classe Monolog par défaut pour gérer ses logs. La documentation à ce sujet vous expliquera comment vous en servir si vous avez besoin d'enregistrer des logs pour votre propre application ; c'est intéressant, n'hésitez pas à vous renseigner.
mailer
Ce service vous renvoie par défaut une instance de Swift_Mailer, une classe permettant d'envoyer des e-mails facilement. Encore une fois, la documentation de SwiftMailer et la documentation de son intégration dans Symfony2 vous seront d'une grande aide si vous souhaitez envoyer des e-mails.
request_stack
Ce service est très important : il vous donne un object qui vous permet de récupérer la requête Request courante via sa méthode getCurrentRequest. Je vous réfère au chapitre sur les contrôleurs, section Request pour plus d'informations sur comment récupérer la session, l'IP du visiteur, la méthode de la requête, etc.

## router
Ce service vous donne accès au routeur (Symfony\Component\Routing\Router). On l'a déjà abordé dans le chapitre sur les routes, c'est le service qui permet de générer des routes.
security.context
Ce service permet de gérer l'authentification sur votre site internet. On l'utilise notamment pour récupérer l'utilisateur courant. Le raccourci du contrôleur $this->getUser() exécute en réalité $this->container->get('security.context')->getToken()->getUser() !
service_container
Ce service vous renvoie le conteneur de services lui-même. On ne l'utilise que très rarement, car, comme je vous l'ai déjà mentionné, il est bien plus propre de n'injecter que les services dont on a besoin, et non pas tout le conteneur. Mais dans certains cas il est nécessaire de s'en servir, sachez donc qu'il existe.
twig
Ce service représente une instance de Twig_Environment. Il permet d'afficher ou de retourner une vue. Vous pouvez en savoir plus en lisant la documentation de Twig. Ce service peut être utile pour modifier l'environnement de Twig depuis l’extérieur (lui ajouter des extensions, etc.).

## templating
Ce service représente le moteur de templates de Symfony2. Par défaut il s'agit de Twig, mais cela peut également être PHP ou tout autre moteur intégré dans un bundle tiers. Ce service montre l'intérêt de l'injection de dépendances : en injectant templating et non twig dans votre service, vous faites un code valide pour plusieurs moteurs de templates ! Et si l'utilisateur de votre bundle utilise un moteur de templates à lui, votre bundle continuera de fonctionner. Sachez également que le raccourci du contrôleur $this->render() exécute en réalité $this->container->get('templating')->renderResponse().

[Source : Openclassroom](http://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-symfony2/les-controleurs-avec-symfony2)