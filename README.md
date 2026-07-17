# SATMap
   This is a MaxSAT-based tool for the Qubit Mapping and Routing Problem, implementing the algorithm described in [[1]](https://pages.cs.wisc.edu/~aws/papers/micro22.pdf). This branch represents the latest version of SATMap and should be used for best results. To reproduce the experimental conditions of the paper, see the [micro22-artifact branch](https://github.com/qqq-wisc/satmap/tree/micro22-artifact).

# Repository Structure
```
satmap/
├── src/                        # Source code
│   ├── satmap.py               # Main entry point
│   ├── architectures.py        # Connectivity graph definitions
│   ├── circuit_filter.py       # Circuit filtering utilities
│   └── route.hs               # Routing module (Haskell)
├── lib/
│   └── Open-WBO-Inc/           # MaxSAT solver (git submodule)
├── examples/                   # Example QASM circuits
│   ├── *.qasm                  # Benchmark circuits
│   ├── jku_constraint_based/   # JKU constraint-based circuits
│   ├── queko/                  # QUEKO benchmark circuits
│   └── variational/            # Variational algorithm circuits (QAOA, VQE)
├── qasm_circuits/              # Extended circuit benchmarks
│   ├── aws_paper_circuits/     # Circuits from the MICRO22 paper
│   ├── bernstein_vazirani/     # Bernstein-Vazirani circuits
│   ├── hamiltonian_simulation/ # Hamiltonian simulation circuits
│   └── random_circuit/         # Random circuit benchmarks
├── run_all.sh                  # Script to run all benchmarks
├── ubuntu_init.sh              # Ubuntu environment setup script
└── README.md
```

# Dependencies

+ A C++ compiler, ``make``, and [GMP](https://gmplib.org/) to build the MaxSAT solver: [Open-WBO-Inc](https://github.com/sbjoshi/Open-WBO-Inc)
+ Python 3.8 or later with the third-party packages ``qiskit``, ``scipy``, and ``pysat``, which can all be installed via ``pip``

There is also a Docker image available [here](https://hub.docker.com/repository/docker/abtinm/qmapping) that provides a Ubuntu environment with the above preinstalled.

# Installation
1. Clone this repo *including the MaxSAT solver* 

   ```$ git clone https://github.com/qqq-wisc/satmap.git  --recurse-submodules```
 
    If you forget the ```--recurse-submodules``` option the first time around, you can fetch the submodule later with 

     ```$ git submodule update --init --recursive```

2. Build the MaxSAT solver. Make sure you have [GMP](https://gmplib.org/) installed. Then build with:
    ```
    $ cd satmap/lib/Open-WBO-Inc/
    $ make r
    ```
    
# Usage
To run SATMap on the file "circ.qasm" on the IBM Tokyo architecture
```
$ python3 src/satmap.py circ.qasm --arch tokyo [options]
```
The choices for options include:
+ ``--k <int>``: Sets the *slice size* for the local relaxation. Smaller values divide the problem into easier to solve subproblems with the trade-off of a degradation in solution quality and higher probability of backtracking. In our experience, the default value of 25 is generally a good choice.
+ ``--cyclic on``: Adds the constraint that the final mapping must be equal to the initial mapping, allowing for solution reuse in a circuit with repeating substructure.
+ ``--timeout <int>``: Sets a total budget (in seconds) for the MaxSAT solver."
+ ``--output_path <file_path>``: Sets a path for saving the output circuit. By default, SATMap writes the result of mapping and routing "fname.qasm" to a file in the home directory called "mapped_fname.qasm."

# Example QASM Circuit
Below is a small example QASM circuit (`examples/4mod5-v0_18.qasm`) that can be used as input to SATMap:
```qasm
OPENQASM 2.0;
include "qelib1.inc";
qreg q[16];
creg c[16];
x q[0];
x q[1];
h q[4];
t q[0];
t q[3];
t q[4];
cx q[3],q[0];
cx q[4],q[3];
cx q[0],q[4];
tdg q[3];
cx q[0],q[3];
tdg q[0];
tdg q[3];
t q[4];
cx q[4],q[3];
cx q[0],q[4];
cx q[3],q[0];
h q[4];
```
To map this circuit onto the IBM Tokyo architecture:
```
$ python3 src/satmap.py examples/4mod5-v0_18.qasm --arch tokyo
```

# Custom Architectures
SATMap includes the "brick-like" 20-qubit IBM Tokyo and heavy-hexagonal 27-qubit IBM Toronto connectivity graphs. It also provides functions for generating linear and nearest-neighbor connectivity graphs with arbitrary dimensions. 

To use a different connectivity graph, generate a text file consisting of an adjacency matrix for the desired graph and pass it as the ``--arch`` argument.
For example, to use a triangle connectivity graph:
 ```
    $ cat triangle.txt 
    [[0,1,0], [0,0,1], [1,0,0]]
    $ python3 src/satmap.py circ.qasm --arch triangle.txt
 ```

## Example: Google Sycamore Topology
Google's Sycamore processor uses a 54-qubit (53 usable) grid topology where qubits are arranged in a rectangular lattice with nearest-neighbor connectivity. Each internal qubit connects to up to 4 neighbors (up, down, left, right).

The Sycamore chip layout can be described as a 6×9 grid with certain qubits removed. Below is an edge list representation of a simplified 12-qubit subset of the Sycamore topology (a 3×4 grid) that can be used with SATMap:
```
$ cat sycamore_subset.txt
[[0,1,0,1,0,0,0,0,0,0,0,0],
 [1,0,1,0,1,0,0,0,0,0,0,0],
 [0,1,0,0,0,1,0,0,0,0,0,0],
 [1,0,0,0,1,0,1,0,0,0,0,0],
 [0,1,0,1,0,1,0,1,0,0,0,0],
 [0,0,1,0,1,0,0,0,1,0,0,0],
 [0,0,0,1,0,0,0,1,0,1,0,0],
 [0,0,0,0,1,0,1,0,1,0,1,0],
 [0,0,0,0,0,1,0,1,0,0,0,1],
 [0,0,0,0,0,0,1,0,0,0,1,0],
 [0,0,0,0,0,0,0,1,0,1,0,1],
 [0,0,0,0,0,0,0,0,1,0,1,0]]
$ python3 src/satmap.py circ.qasm --arch sycamore_subset.txt
```
The qubit layout for this subset corresponds to:
```
0 — 1 — 2
|   |   |
3 — 4 — 5
|   |   |
6 — 7 — 8
|   |   |
9 —10 —11
```
For the full 53-qubit Sycamore processor, generate the complete adjacency matrix following the same nearest-neighbor grid pattern with the appropriate qubit removals.

# Fun Fact
Why do quantum computers never get lost? Because they always check every possible route at the same time.

# References
[1] Abtin Molavi, Amanda Xu, Martin Diges, Lauren Pick, Swamit Tannu, Aws Albarghouthi. “Qubit
mapping and routing via MaxSAT.” *Proceedings of the 55th IEEE/ACM International Symposium
on Microarchitecture* (MICRO 22).
