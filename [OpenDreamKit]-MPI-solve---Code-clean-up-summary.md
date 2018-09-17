__NOTE__: This page is meant to be updated according to the identification notes from [the project board](https://github.com/linbox-team/linbox/projects/1).

```c++
template<class Vector, class Blackbox, class SolveMethod, class DomainCategory>
Vector& solve(Vector& x,
              const Blackbox& A,
              const Vector& b,
              const DomainCategory& tag,
              const SolveMethod& M);
```

- `Blackbox` might not be a BB *per se*;
- `DomainCategory` is reached through `FieldTraits<typename Blackbox::Field>::categoryTag()` which points to `struct ClassifyRing<Field>::categoryTag` which goes down to things like `RingCategories::RationalTag` (or `IntegerTag`, `ModularTag`);
- `SolveMethod` is something like `Method::Hybrid`, `Method::Elimination`, `Method::CRA`.

## Bugs

- Determine what this is (by bboyer in 61f986733ef5f66d02a81c449892b1daf91bca24):
```c++
//x @todo temporary - fix this
//#define inBlasRange(p) true
```

## Design issues

- [ ] `solve.h` There are *some* definitions of `solvein`, but they still take `(Vector& x, const Matrix& A, const Vector& b)`? That does not seem in-place and should be removed.
- [ ] Choosing between `Method::Elimination` and `Method::CRA` feels strange. In `CRA`, what method does it uses underlying?

## Code duplication

## Test-coverage lack

- [ ] Should write a test that try all combinaisons of SolveMethod/Matrix.

## Benchmark coverage lack
