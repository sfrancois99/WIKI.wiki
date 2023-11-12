# Clean Code

## Unlocking Clean Code: 20 Architectural Tips for Every Developer
Lien Article DZone : https://dzone.com/articles/clean-code-tips?
  
**Clarity over shortcuts** ... la clarté et la lisibilité doivent toujours primer sur la concision.  
  
Clean Architecture principles are pivotal for any software developer aiming to produce robust, maintainable, and scalable software. Understanding and implementing these concepts can significantly elevate your programming prowess. Here’s a deeper dive into 20 essential architectural insights:

1. **The Dependency Rule**: At the heart of [Clean Architecture](https://dzone.com/articles/remembering-clean-architecture) is the [Dependency Rule](https://dzone.com/articles/solving-dependency-conflicts-in-maven). It mandates that source code dependencies should always point inward. This inward directionality ensures a resilient foundation, emphasizing the separation of concerns and fostering a more maintainable structure. Tools like NDepend aren't just handy; they're essential for developers keen on visual checks and balances.  

2. **Entities first**: Before you even think of databases or frameworks, it's crucial to focus on business rules. By honing in on entities initially, you're guarding your software against the pitfalls of tight coupling. This prioritization assures that business logic remains independent, versatile, and agile.  

3. **Decouple frameworks**: In the dynamic world of programming, it's tempting to intertwine business logic with framework-specific code. However, true brilliance lies in maintaining separation. For instance, while using ASP.NET Core web API, always keep a protective layer between your core code and the Entity Framework.  

4. **Databases as external details**: A hallmark of a seasoned developer is their ability to treat databases, frameworks, and third-party libraries as mere external details. This perspective ensures that the core business logic remains consistent and unperturbed, irrespective of external changes or upgrades.  

5. **Leverage Data Transfer Objects (DTOs)**: [DTOs](https://dzone.com/articles/practical-php/practical-php-patterns-data) are the unsung heroes of software architecture. They play a pivotal role in ensuring data moves seamlessly across layers without any unnecessary entanglement of business logic.  

6. **Beware of large classes**: Large classes are more than just unwieldy; they're often a sign of underlying design flaws. An expansive class is a ticking time bomb, prone to errors and complications. It's imperative to be proactive, splitting such classes and ensuring clarity of purpose for each segment.  

7. **Shun global state**: The allure of global states is undeniable, but so are the tight coupling and unpredictability they introduce. Instead of succumbing to their apparent convenience, opt for explicit dependency passing, ensuring more structured and reliable code.  

8. **Prioritize configurability**: In a constantly evolving tech landscape, adaptability is key. By externalizing configuration details and leveraging features like .NET Core’s built-in configuration system, you're not just adding layers of flexibility; you're future-proofing your application.  

9. **Database agnosticism**: Your software should be a chameleon, adapting to whichever database environment it finds itself in, be it SQL, NoSQL, or even flat files. This adaptability ensures unparalleled flexibility, easy maintainability, and scalability tailored to any project's unique needs.  

10. **Unit testing**: Beyond mere validation, unit testing is a testament to the health of every application layer. It's the safety net every developer needs, ensuring that core components interact harmoniously without unexpected hiccups.  

11. **Clarity over shortcuts**: The siren song of shortcuts can be tempting. But clarity and readability should always trump brevity. This focus ensures that, whether it's you revisiting the code or a new team member diving in, the experience is smooth and intuitive.  

12. **Cohérence dans le nommage**: Le pouvoir des conventions de nommage cohérentes ne peut être surestimé. Cette uniformité sert de feuille de route, guidant les développeurs tout au long du code, facilitant ainsi la maintenance et les améliorations.  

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