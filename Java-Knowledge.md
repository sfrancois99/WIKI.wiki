# Connaissances de bases pour les tests Java

## 1. Différence entre Overloading(surcharge) et Overriding(redéfinition)
[What is difference between Overloading and Overriding in Java?](https://www.java67.com/2012/09/difference-between-overloading-vs-overriding-in-java.html?m=1)  
1- La **surcharge** a lieu au "**Compile Time**" alors que la **redéfinition** a lieu au "**RunTime**".  
2- On peut **surcharger** une méthode dans la même classe alors qu'on ne peut **redéfinir** une méthode que dans une sous-classe.  
3- On peut **surcharger** une méthode **static** alors qu'on ne peut pas **redéfinir** une méthode **static**. Le fait de déclarer la même méthode **static** dans une sous-classe va cacher la méthode de la super-classe.  
4- Les méthodes **surchargées** sont liées à l'aide d'une **liaison statique** et le type de variable de référence est utilisé tandis que les méthodes **redéfinies** sont liées à l'aide d'une **liaison dynamique** basée sur l'objet réel.  

## 1.1 Overloading(surcharge)
1- La première règle pour **surcharger** une méthode est de modifier sa signature.  
2- Attention! Garder la même signature et simplement changer le type de retour va occasionner une erreur à la compilation : "duplicate method X in type Y".

**[<<Home](Home) | [<Back](Java)**