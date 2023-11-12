# Clean Code

## Déverrouiller du code propre : 20 conseils architecturaux pour chaque développeur  
Lien Article DZone : https://dzone.com/articles/clean-code-tips?
  
**Clarity over shortcuts** ... la clarté et la lisibilité doivent toujours primer sur la concision.  
  
Les principes de la Clean Architecture sont essentiels pour tout développeur de logiciels souhaitant produire des logiciels robustes, maintenables et évolutifs. Comprendre et mettre en œuvre ces concepts peut améliorer considérablement vos prouesses en programmation. Voici une plongée plus approfondie dans 20 idées architecturales essentielles :  

1. **La règle de dépendance**: Au cœur de la [Clean Architecture](https://dzone.com/articles/remembering-clean-architecture) se trouve la [règle de dépendance](https://dzone.com/articles/solving-dependency-conflicts-in- maven). Il exige que les dépendances du code source soient toujours pointées vers l’intérieur. Cette direction vers l’intérieur garantit une fondation résiliente, mettant l’accent sur la séparation des préoccupations et favorisant une structure plus maintenable. Des outils comme NDepend ne sont pas seulement pratiques ; ils sont essentiels pour les développeurs passionnés par les contrôles visuels.  

2. **Les entités d'abord** : Avant même de penser aux bases de données ou aux frameworks, il est crucial de se concentrer sur les règles métier. En vous concentrant initialement sur les entités, vous protégez votre logiciel contre les pièges du couplage fort. Cette priorisation garantit que la logique métier reste indépendante, polyvalente et agile.  

3. **Découpler les frameworks** : Dans le monde dynamique de la programmation, il est tentant d’associer la logique métier au code spécifique au framework. Cependant, le véritable génie réside dans le maintien de la séparation. Par exemple, lorsque vous utilisez l'API Web ASP.NET Core, conservez toujours une couche de protection entre votre code principal et Entity Framework.  

4. **Bases de données comme détails externes** : La marque d’un développeur chevronné est sa capacité à traiter les bases de données, les frameworks et les bibliothèques tierces comme de simples détails externes. Cette perspective garantit que la logique métier principale reste cohérente et imperturbable, quels que soient les changements ou mises à niveau externes.  

5. **Tirer parti des objets de transfert de données (DTOs)** : Les [DTOs](https://dzone.com/articles/practical-php/practical-php-patterns-data) sont les héros méconnus de l’architecture logicielle. Ils jouent un rôle central en garantissant que les données circulent de manière transparente entre les couches sans aucun enchevêtrement inutile de logique métier.  

6. **Attention aux classes énormes** : Les classes énormes sont plus que lourdes ; elles sont souvent le signe de défauts de conception sous-jacents. Une classe énorme est une bombe à retardement, sujette aux erreurs et aux complications. Il est impératif d'être proactif, de diviser ces classes et de garantir la clarté de l'objectif de chaque segment.  

7. **Éviter l’État "Global"** : L’attrait des États "Globaux" est indéniable, tout comme le couplage étroit et l’imprévisibilité qu’ils introduisent. Au lieu de succomber à leur apparente commodité, optez pour le passage explicite des dépendances, garantissant ainsi un code plus structuré et plus fiable.  

8. **Donner la priorité à la configurabilité** : Dans un paysage technologique en constante évolution, l’adaptabilité est essentielle. En externalisant les détails de configuration et en exploitant des fonctionnalités telles que le système de configuration intégré de .NET Core, vous n'ajoutez pas seulement des couches de flexibilité ; vous pérennisez votre application.  

9. **Agnosticisme des bases de données** : Votre logiciel doit être un caméléon, s'adaptant à l'environnement de base de données dans lequel il se trouve, qu'il s'agisse de SQL, NoSQL ou même de fichiers plats. Cette adaptabilité garantit une flexibilité inégalée, une maintenabilité facile et une évolutivité adaptée aux besoins uniques de tout projet.  

10. **Les tests unitaires** : Au-delà de la simple validation, les tests unitaires témoignent de la santé de chaque couche applicative. Il s'agit du filet de sécurité dont tout développeur a besoin, garantissant que les composants principaux interagissent harmonieusement sans contretemps inattendus.  

11. **La Clarté au dessus des raccourcis** : Le chant des sirènes des raccourcis peut être tentant. Mais la clarté et la lisibilité doivent toujours primer sur la concision. Cette orientation garantit que, qu'il s'agisse de la révision du code ou de l'arrivée d'un nouveau membre de l'équipe, l'expérience est fluide et intuitive.  

12. **Cohérence dans le nommage** : Le pouvoir des conventions de nommage cohérentes ne peut être surestimé. Cette uniformité sert de feuille de route, guidant les développeurs tout au long du code, facilitant ainsi la maintenance et les améliorations.  

13. **Maintenir des frontières "boundaries" claires** : Une frontière bien définie agit comme une forteresse, protégeant la logique centrale des influences externes, qu'il s'agisse d'interfaces utilisateur, de bases de données ou de services externes. Cette délimitation claire favorise la modularité, pierre angulaire d'une architecture logicielle efficace.  

14. **Adoptez des structures de données immuables** : Les structures de données immuables s’apparentent à un bouclier de confiance, protégeant contre les erreurs involontaires et garantissant la prévisibilité. Leur adoption peut réduire considérablement les bogues et garantir un environnement de code plus stable.  

15. **Injection de dépendance (Dependency Injection DI)** : L'injection de dépendances ([DI](https://dzone.com/articles/about-dependency-injection)) n'est pas seulement un mot à la mode ; ça change la donne. DI inverse les dépendances, ouvrant la voie à une modularité et une testabilité améliorées. En dissociant les composants et en les rendant interchangeables, DI offre aux développeurs une flexibilité inégalée..  

16. **Le principe DRY** : "Don't Repeat Yourself" La répétition est l’antithèse de l’efficacité. En adhérant au principe « Ne vous répétez pas », les développeurs peuvent centraliser et réutiliser le code, rationalisant ainsi les processus et garantissant un écosystème logiciel harmonieux..  

17. **Le principe KISS** : "Keep It Simple and Straightforward" La complexité est l’ennemie de l’efficacité. En gardant des architectures simples et directes, les développeurs peuvent s'assurer qu'ils bâtissent sur une base solide et facilement compréhensible.  

18. **Le principe YAGNI** : "You Aren't Gonna Need It" Prédire les besoins futurs peut conduire à une ingénierie excessive. Le principe « Vous n'en aurez pas besoin » est un rappel de la nécessité de construire pour le présent, en garantissant un code simple et axé sur un objectif précis.  

19. **Documenter les décisions** : Une décision architecturale bien documentée est une bouée de sauvetage pour les membres actuels de l’équipe et les futurs membres. En tenant un journal de décision complet, la justification des choix devient claire, ouvrant la voie à des modifications futures éclairées.  

20. **Limiter les paramètres d'une fonction** : La simplicité doit imprégner tous les aspects de l’architecture, y compris la conception des fonctions. Limiter les paramètres à un maximum de trois ou quatre garantit la lisibilité et évite une complexité excessive. La surcharge des fonctions avec d'innombrables paramètres non seulement confond les développeurs, mais peut également introduire des dépendances inutiles et augmenter le risque d'erreurs.  

## Conclusion

Une architecture propre "Clean architecture" ne consiste pas seulement à suivre un ensemble de règles ou à apprendre la programmation ; il s'agit d'adopter un état d'esprit. Il s'agit de reconnaître l'importance de limites claires, de maintenabilité et d'évolutivité dans la conception de logiciels..  

Dans le paysage numérique en évolution d'aujourd'hui, où les solutions et les projets de données basés sur l'IA deviennent la norme, il est plus important que jamais de disposer d'une base architecturale solide. En internalisant et en mettant en œuvre ces 20 connaissances architecturales, les développeurs peuvent naviguer dans le monde dynamique du développement logiciel avec plus de confiance et de précision. N'oubliez pas qu'au cœur de toute application géniale se trouve une architecture robuste, adaptable et intuitive.  

Donnez la priorité à ces principes et regardez votre logiciel prospérer dans n’importe quel environnement.






**[<Concepts](Concepts)**