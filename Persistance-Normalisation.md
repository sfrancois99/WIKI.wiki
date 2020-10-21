# Les Formes Normales

## 1. 1ère Forme Normale **1FN**
  
- Une relation est **1FN** si elle possède une clé et dont tous les attribut sont **atomiques** (non décomposables).  
  Exemple : PERSONNE (**_Id_personne_**, Nom, Prenom, Age).  
- Un attribut ne peut pas être un ensemble de valeurs.
  Contre Exemple : PERSONNE (**_Id_personne_**, Nom_prenom, Age). l'attribut **Nom_prenom** n'est **pas atomique** et doit être décomposé en 2 attributs Nom et Prenom pour respecter 1FN.  

## 2. 2ème Forme Normale **2FN**
- Une relation est **2FN** si :  
  - Elle est 1FN.  
  - Si tout attribut n'appartenant pas à la clé ne dépend pas d'une partie de la clé.  
  
## 3. 3ème Forme Normale **3FN**
- Une relation est **3FN** si :  
  - Elle est 1FN. 

**[<Back](Persistance) | [<<Home](Home)**