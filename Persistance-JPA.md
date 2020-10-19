# JPA

## 1. FetchType (stratégie de chargement)
  
Lien : https://thoughts-on-java.org/entity-mappings-introduction-jpa-fetchtypes  
    
**OPENJPA :**  
- Pour les relations (...ToOne) (**OneToOne** et **ManyToOne**) 1-1 et N-1 c'est **EAGER**  
- Pour les relations "...ToMany" (**OneToMany** et **ManyToMany**) 1-N et M-N c'est **LAZY**  
  
Toutes les implémentations de JPA doivent suivre ces règles pour être conformes.  

## 2. Exemple de relation @ManyToMany
  - Exemple de relation **@ManyToMany** entre **FreeStep** et **Module** via via la propriété **setOfLicenseModulesForVisibility** de **FreeStep**.  
  
### 2.1 ...

- ...  
  
### 2.2 ...


**[<Back](Persistance) | [<<Home](Home)**