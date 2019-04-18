# ODK Linbox meeting 2019-04-17 CR

## Alexis

- "solve-refacto" fixes
    - DONE + MERGED: Rq: ajouter des constructeurs des methodes avec les valeurs de certains champs pour éviter 2 lignes (constr + set)
- Dixon refacto: branch "dixon-refacto"
    - DONE: `DixonSolver<Method::Dixon>` -> `DixonSolver<Method::DenseElimination>`
    - DONE: encapsulation des param de monolithicSolve dans la méthode
    - TODO: sortir la partie MinDenomCert dans une méthode à part
- test-serialize: 
    - TODO: fixer unserialize
- Jenkins:
    - TODO: fixer les size_t-> int64_t restant dans les builds OSX
- MultiModDixon [D1a]
    - TODO: Commencer travail. Cf le papier: https://cs.uwaterloo.ca/~astorjoh/p92-chen.pdf

## Zhu

- SG1: exposer paladin dans sage: in progress
    - ajout des helpers pour:
        - DONE + MERGED: Det
        - DONE + MERGED: rank profile (et les autres): ajouter des calls avec le parhelper dans la test suite (en plus des calls sans helper actuels)
        - DONE + MERGED: rank
        - DONE (review): solve
        - DONE (review): echelon
    - TODO: FFLAS_SEQUENTIAL dans test-solve -> il faut l'enlever et réparer le pb
    - TODO: paralleliser les codes rns au niveau CRT pour fgemv<ZZ>: s'appuyer sur l'existant:
        * compose helpers et RNSModular dans fflas_fgemm/fgemm_classical_mp.inl
        * ex: ParSeqHelper::Compose<ParSeqHelper::Parallel<CuttingStrategy::RNSModulus, StrategyParameter::Threads>, ParSeqTrait> 
        * à adapter dans fflas_fgemv_mp.inl