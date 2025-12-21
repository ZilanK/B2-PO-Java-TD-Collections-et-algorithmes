# B2-PO-Java-TD-Collections-et-algorithmes

  
  
  
  

1 - Comparaisons

#### 1.1. Créer le projet B2GNSAlgo11 ainsi que le package fr.gns.app, puis importer la classe joueur ainsi que la classe principale de l'application AppComparerJoueurs.

![1.1](/img/1.1 "Question 1.1")`

  
  

#### 1.2. Après compilation exécution du programme, expliquer le résultat obtenu lors de l'évaluation de l'expression jr1 == jr2 ?

  
  

L'opérateur == compare les références des objets c'est-à-dire leurs adresses mémoire. Même si jr1 et jr2 ont les mêmes valeurs ils sont stockés à des adresses différentes en mémoire. Donc, jr1 == jr2 retourne false.

  
  

#### 1.3. Après compilation exécution du programme, expliquer le résultat obtenu lors de l'évaluation de l'expression jr1.equals( jr2 ) ?

  
  

La méthode equals() compare les valeurs des attributs des objets, elle retourne true si les attributs de jr1 et jr2 sont identiques. Dans ce cas, jr1.equals(jr2) retourne true car les valeurs sont identiques.

  
  

#### 1.4. Créer le projet B2GNSAlgo12 ainsi que le package fr.gns.app, puis importer la classe joueur ainsi que la classe principale de l'application AppComparerJoueurs.
![1.4](/img/1.4.png "Question 1.4")
  
  



  
  

#### 1.5. Implémenter la méthode equals(Joueur) de la classe Joueur.

```java
public boolean equals(Joueur autre) {
    return this.numero == autre.numero;
}
```
  
  

#### 1.6. Après compilation exécution du programme, expliquer le résultat obtenu lors de l'évaluation de l'expression jr1 == jr2 ?

  
  

L'opérateur == compare les références des objets c'est-à-dire leurs adresses mémoire. Même si jr1 et jr2 ont les mêmes valeurs ils sont stockés à des adresses différentes en mémoire. Donc, jr1 == jr2 retourne false.

  
  

#### 1.7. Après compilation exécution du programme, expliquer le résultat obtenu lors de l'évaluation de l'expression jr1.equals( jr2 ) ?

#### 1.7– Créer le projet B2GNSAlgo13 ainsi que le package fr.gns.app, puis importer la classe Joueur ainsi que la classe principale de l'application AppComparerJoueurs.
![1.7](/img/1.7.png "Question 1.7")

#### 1.8– Implémenter la méthode compareTo(Joueur) de la classe Joueur.
```java
public int compareTo(Joueur autre) {
    	if (this.nbVictoires > autre.nbVictoires) {
    		return 1;
    	}
    	
    	else if (this.nbVictoires < autre.nbVictoires) {
    		return -1;
    	}	
    	
    	else {
    		return 0;
    		}

    }
   ```


#### 1.9– Compiler puis exécuter le programme. Vérifier les résultats obtenus.
![1.9](/img/1.9.png "Question 1.9")

#### 2.1– Créer le projet B2GNSAlgo21 ainsi que le package fr.gns.app, puis importer la classe joueur et la classe principale de l'application AppTrierParNbVictoires.
![2.1](/img/2.1.png "Question 2.1")

#### 2.2– Compléter le code de la méthode main() dans le but de rechercher et d'afficher le joueur qui a remporté le moins de victoires. Compiler et exécuter le programme. Vérifier les résultats obtenus.
```java
Joueur joueurMinVictoires = Collections.min(joueurs);
        System.out.println("\nCelui qui a remporté le moins de victoires :");
        System.out.println(joueurMinVictoires);
 ```

#### Résultat obtenu : 
Celui qui a remporté le moins de victoires :
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]

#### 2.3– Compléter le code de la méthode main() dans le but de trier dans l'ordre croissant (critère de tri : nombre de victoires) puis d'afficher (après la phase de tri) la liste des joueurs. Compiler et exécuter le programme. Vérifier les résultats obtenus.

```java
  Collections.sort(joueurs); 
        
        System.out.println("\nListe triée des joueurs :");
        for (Joueur joueur : joueurs) {
            System.out.println(joueur);
        }
  ```

#### Résultat obtenu : 

Liste des joueurs :
Joueur [numero=101, nom=BRAAS, pays=France, nbVictoires=25]
Joueur [numero=102, nom=DARBOE, pays=France, nbVictoires=30]
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]
Joueur [numero=104, nom=GAMBO, pays=France, nbVictoires=28]
Joueur [numero=105, nom=LUCINA, pays=France, nbVictoires=33]
Joueur [numero=107, nom=MEHDAOUI, pays=France, nbVictoires=27]
Joueur [numero=108, nom=VICENTE, pays=France, nbVictoires=37]
Joueur [numero=109, nom=MELLAJI, pays=France, nbVictoires=18]
Joueur [numero=111, nom=SIF, pays=France, nbVictoires=25]

Celui qui a remporté le moins de victoires :
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]

Liste triée des joueurs :
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]
Joueur [numero=109, nom=MELLAJI, pays=France, nbVictoires=18]
Joueur [numero=101, nom=BRAAS, pays=France, nbVictoires=25]
Joueur [numero=111, nom=SIF, pays=France, nbVictoires=25]
Joueur [numero=107, nom=MEHDAOUI, pays=France, nbVictoires=27]
Joueur [numero=104, nom=GAMBO, pays=France, nbVictoires=28]
Joueur [numero=102, nom=DARBOE, pays=France, nbVictoires=30]
Joueur [numero=105, nom=LUCINA, pays=France, nbVictoires=33]
Joueur [numero=108, nom=VICENTE, pays=France, nbVictoires=37]


#### 2.4– Créer le projet B2GNSAlgo22 ainsi que le package fr.gns.app, puis importer les classes Joueur, ComparateurNbVictoires et AppTrierParNbVictoires.
![2.4](/img/2.4.png "Question 2.4")


#### 2.5– Compléter le code source de la classe ComparateurNbVictoires, ainsi que celui de la classe principale AppTrierParNbVictoires. Enfin, compiler et exécuter le programme puis vérifier les résultats obtenus.

#### Résultat : 

Liste des joueurs :
Joueur [numero=101, nom=BRAAS, pays=France, nbVictoires=25]
Joueur [numero=102, nom=DARBOE, pays=France, nbVictoires=30]
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]
Joueur [numero=104, nom=GAMBO, pays=France, nbVictoires=28]
Joueur [numero=105, nom=LUCINA, pays=France, nbVictoires=33]
Joueur [numero=107, nom=MEHDAOUI, pays=France, nbVictoires=27]
Joueur [numero=108, nom=VICENTE, pays=France, nbVictoires=37]
Joueur [numero=109, nom=MELLAJI, pays=France, nbVictoires=18]
Joueur [numero=111, nom=SIF, pays=France, nbVictoires=25]



Liste triée des joueurs :
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]
Joueur [numero=109, nom=MELLAJI, pays=France, nbVictoires=18]
Joueur [numero=101, nom=BRAAS, pays=France, nbVictoires=25]
Joueur [numero=111, nom=SIF, pays=France, nbVictoires=25]
Joueur [numero=107, nom=MEHDAOUI, pays=France, nbVictoires=27]
Joueur [numero=104, nom=GAMBO, pays=France, nbVictoires=28]
Joueur [numero=102, nom=DARBOE, pays=France, nbVictoires=30]
Joueur [numero=105, nom=LUCINA, pays=France, nbVictoires=33]
Joueur [numero=108, nom=VICENTE, pays=France, nbVictoires=37]



#### 3.1– Créer le projet B2GNSAlgo31 ainsi que le package fr.gns.app, puis importer les classes Joueur et AppRechercherJoueur.
![3.1](/img/3.1.png "Question 3.1")

#### 3.2– Compiler et exécuter le programme puis expliquer le résultat obtenu.

#### Résultat :
Liste des joueurs :



Joueur [numero=101, nom=BRAAS, pays=France, nbVictoires=25]
Joueur [numero=102, nom=DARBOE, pays=France, nbVictoires=30]
Joueur [numero=103, nom=FERT, pays=France, nbVictoires=18]
Joueur [numero=104, nom=GAMBO, pays=France, nbVictoires=28]
Joueur [numero=105, nom=LUCINA, pays=France, nbVictoires=33]
Joueur [numero=107, nom=MEHDAOUI, pays=France, nbVictoires=27]
Joueur [numero=108, nom=VICENTE, pays=France, nbVictoires=37]
Joueur [numero=109, nom=MELLAJI, pays=France, nbVictoires=18]
Joueur [numero=111, nom=SIF, pays=France, nbVictoires=25]


Position du joueur dans la liste :
-1


#### 3.3– Créer le projet B2GNSAlgo32 ainsi que le package fr.gns.app, puis importer les classes Joueur et AppRechercherJoueur.
![3.3](/img/3.2.png "Question 3.3")

#### 3.4– Après compilation et exécution du programme, expliquer le résultat obtenu lors de la recherche du joueur numéro 105.
Résultat :
Joueur [numero=105, nom=LUCINA, pays=France, nbVictoires=33]

