# Java SE

## 1. Programme de versionning de Java SE
### 1.1. ORACLE
- [java-va-t-il-devenir-payant?](https://blog.invivoo.com/java-va-t-il-devenir-payant)  
### 1.2. Solutions alternatives
- OpenJDK  
    

## 2. Tips

### 2.1. substring()
- 4 premiers caractères : str.substring(0, 4);  
- 4 derniers caractères : str.substring(str.length() - 4);  

### 2.2. Collection
- List.of(...) attention cela créé une liste immutable.  
- Arrays.asList(...) attention cela créé une java.util.Arrays$ArrayList et non pas une java.util.ArrayList. On ne peut ni ajouter ni retirer d'élément d'une liste ainsi créée. Si l'on essaye, on aura une java.lang.UnsupportedOperationException.  

#### 2.2.1 Méthodes pour instancier une liste
- Pour instancier une liste sur une seule ligne : **`var maListe = new ArrayList(Arrays.asList(array))`**  
- https://www.baeldung.com/java-init-list-one-line  
- https://www.baeldung.com/java-arrays-aslist-vs-new-arraylist  
  

**[<Back](Java) | [<<Home](Home)**