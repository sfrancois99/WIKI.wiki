**[<<Home](Home)**
# Angular, NodeJS, JavaScript, TypeScript


## 1. Angular
### 1.1 Installation
1) installer NodeJS via Chocolatey  
2) installer Angular Cli de façon globale : **npm install -g @angular/cli** ou **yarn global add @angular/cli**  


### 1.2 Liens pour Angular
https://blog.angular.io/  


## 2. NodeJS
- Connaitre la version de NodeJS installée :  `node -v`  
- Upgrade avec Chocolatey :  `choco upgrade nodejs -y`  
    
## 3. Angular Cli
https://www.npmjs.com/package/@angular/cli  

## 4. npm
### 4.1. commandes
- Upgrade : `npm install -g npm`  

### 4.2. Diverses notions
package-lock.json : [package-lock : les mauvaises pratiques à bannir](https://blog.boris.sh/blog/package-lock-les-mauvaises-pratiques-a-bannir-pour-un-projet-stable)

### 4.3. Erreurs rencontrées
Erreur : _Error with http(s) request: Error: self signed certificate in certificate chain_
=> lancer la commande `npm set strict-ssl false` et relancer la commande d'installation.  
Optionnellement, suite à l'installation, lancer la commande `npm set strict-ssl true` pour ré-activer La validation ssl de npm.  

## 5. Yarn

https://classic.yarnpkg.com/en/docs/cli/  
yarn.lock   

## 6. JavaScript


## 7. TypeScript

## 8. Framework CSS

https://dzone.com/articles/choosing-the-best-css-frameworks-for-enterprise  

**[<<Home](Home)**