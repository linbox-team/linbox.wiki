# Planning LinBoxODK

## Priority: Dixon lifting

- clean-up solutions/solve.h [SV1]
  * test-suite [SV2]
  * bench-suite [SV3]
- [clean-up] Dixon lifting sequentiel [L1]
  * [new algo/ cleanup] solution Hadamard and limit num,den of solution of linear system [H1]
  * (Parallelization OMP, very low priority) [H1.1]
  * [cleanup] ratreconstruct [R1]

### Dense
  - [new algo] implem Dixon-CRT-BLAS3 à la IML sequential (Chen Storjohann) [D1]
  - [parallelization] Dixon-CRT-BLAS3 with OMP (paladin within [D1] result) [D2]
### Sparse
  - [parallelization] Dixon generic OMP (Wiedemann, sparseGauss) (lesser priority) [C1]
  - [algo] improve sparseGauss seq (move SPASM in LinBox) [C2]

## Parallelization MPI
  - serialization -> done [M1]
  - communicator basé sur sérialization -> [M2]
  - [cleanup] finir la passe de cleanup sur solveCRAMPI [M3]
  - [parallelization] Cleanup faire marcher CRA-OMP [M4] 
  - [parallelization] CRAMPI au niveau noeud (appel un autre algo seq ou OMP sur chaque noeud, par ex CRA-OMP ou Dixon-CRT-BLAS3)  [M5]

## Integration of parallel computation in Sage
  - exposer FFLAS-Paladin dans Sage fgemm, PLUQ, [SG1] 
  - exposer LinBox parallel (OMP en priorité) dans SAge: ratsolve, (smith) [SG2]

## Priorité moindre: 
  - reduction simultanée de A mod p1,p2, .. pk + parallelization [MP1]
  - reconstruction CRT parallélisée [MP2]
## Benchmarks
  - Reflechir à des use-case pour des dimensions types. [B1]
  - benchs et expe [B2]

# Upcoming tasks

- Alexis: [M1] [M2] [M3] [H1] [SV2] [SV1] [R1]
- Zhu: [M3] [M4] [M5] [D2] [B1] [SV3]
- Group (CP, JGD, AB, HZ): [L1] [D1]

Milestones: 
- T1: 05/12/2018 [M1,M2] 
- T2: 16/01/2019 [H1]
- T3: 13/02/2019 [SV1,SV2,SV3] [M3, M4]  [M5] [B1] 
- T4: 06/03/2019 [L1]  [SG1]  
- T5: 03/04/2019 [D1,D2] [SG2]  ([MP1,MP2]) ([R1])
- T6: 02/05/2019 [C1,C2]  [B1] [B2]

Effective:
- 27/03/2019: 
  - DONE: [H1] [M1,M2,M3]
  - CANCEL: [M4,M5]
  - REVIEW: [SV1,SV2]
  - WIP: [SV3] [SG1]
  - TODO: [L1,R1] [D1,D2] [C1,C2] [SG2] [B1,B2] ([MP1,MP2])