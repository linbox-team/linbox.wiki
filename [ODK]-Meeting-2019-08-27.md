# ODK Linbox meeting 2019-08-27 CR


## Alexis:

 * parametre nb_primes: pas forcément 6x mais moins sur des grosses instances
 * merge avec le Dixon classique:
   -> fini, marche avec les cas rectangulaires

* attaqué CUBLAS avec Zhu
    - pb sur cluster calcul faux avec CUBLAS sur K<XX> luke39
    - essayer avec ZRIng double
    - regarder les benchmark-fgemm sur la machine
* ouvrir une PR cublas et PR RNS Dixon

## Zhu 
* hybrid OMP 226
   - facteur 1.44 bizarre: comprendre d'où vient le -inf quand on l'enlève et refaire des benchs

PR padalin CREA 227
   - enlever tous les omp
   - fusionner SMP et paladin

### TODO de la semaine 
 - Zhu CUBLAS sur un gros noeud
 - Alexis:
   - courbes en sequentiel à bitsize fixée varier n et voir où rnsdixon croise dixon, meme chose à n fixé et bitsize variable
   - courbes en parallèle avec des histo multicolores par tranche montrant la répartition des différentes phases de l'algo.


Infographie à faire:
 
 - trouver un seuil en  sequentiel entre dixon vs rnsdixon selon n et bitsize (autotune)
 - trouver un critére pour équilibrer init et lift, en utilisant evtlmnt un autotune cf plus haut