# Les Formes Normales

## 1ère Forme Normale **1FN**
  
- Une relation est **1FN** si elle possède une clé et dont tous les attribut sont **atomiques** (non décomposables).  
  Exemple : La relation PERSONNE (**_id_personne_**, nom, prenom, genre) respecte 1FN. 
- Un attribut ne peut pas être un ensemble de valeurs.  
  Exemple : La relation PERSONNE2 (**_Id_personne_**, Nom_prenom, genre) ne respecte pas 1FN car l'attribut **Nom_prenom** n'est **pas atomique** et doit être décomposé en 2 attributs Nom et Prenom.  

## 2ème Forme Normale **2FN**
- Une relation est **2FN** si :  
  - Elle est 1FN.  
  - Si tout attribut n'appartenant pas à la clé ne dépend pas d'une partie de la clé.  
  - Dit autrement : Un attribut non clé ne dépend pas d’une partie de la clé mais de toute la clé.  
  - Dit encore autrement : L'identifiant peut être composé de plusieurs attributs mais les autres attributs de l'entité doivent dépendre de **l'identifiant en entier** (et non pas une partie de cet identifiant).   

Exemple : La relation R ( **_a1, a2, a3_**, a4, a5, a6) n'est pas 2FN si a5 ne dépend que de a2.  

Corollaire : Une relation ayant **une clé** formée d’un **seul attribut** est donc en 2FN.  
  

## 3ème Forme Normale **3FN**
- Une relation est **3FN** si :  
  - Elle est 2FN.  
  - Si tous les attributs non clé dépendent directement de la clé.  
  - Dit autrement : Si tout attribut non clé ne dépend pas d'un attribut non clé.  
  
Exemple : La relation R ( **_a1, a2, a3_**, a4, a5, a6) n'est pas 3FN si a6 dépend de a4.  
  
**[<Back](Persistance) | [<<Home](Home)**