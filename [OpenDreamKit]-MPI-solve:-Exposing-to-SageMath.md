## The problem

MPI is not threads, we **cannot fork** the program at a certain point,
excepting it to distribute the following computations.

If the end user want to do complicated things then call for a `det`,
I would except to be able to distribute the `det` only.
But it would require the user to launch the program with `mpirun`,
doing the same bunch of stuff on each node, or managing to
specify that the first part is only for the master node.

### Proposal 1: threads?

Using threads would limit us to non-distributed. 

### Proposal 2: language

User could encapsulate its code to say what should be run on the main node,
and is required to have run the program through `mpirun`, otherwise nothing runs.

Code sample:
```c++
LINBOX_MPI_INIT();

LinBox::Matrix A();
LINBOX_MPI_IF_MASTER_BEGIN();
// Complicated linbox code computing A...
LINBOX_MPI_IF_MASTER_END();

// Will consider A on master is the only legit, and internally distribute.
auto d = det(A, ParallelHelper::MPI); 

LINBOX_MPI_FINALIZE();
```

### Proposal 3: binary solutions

We could make a binary of the `det` solution that takes some matrix
as input (filename below) and outputs the result.

The user could simply call:
```c++
// Complicated linbox code computing A...

auto d = det(A, ParallelHelper::MPI);
```

The user does not worry about anything here.
The internal would call the binary through `mpirun /usr/bin/linbox-det tmp.mat`.
We need the user to have configured classic OpenMPI environmental variables
or have new linbox config info for more arguments decided what are the nodes.
While that, the main program is sleeping waiting for the result?

See: https://stackoverflow.com/a/11185654