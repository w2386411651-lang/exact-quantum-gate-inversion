# Seven calls for clean qubit inversion over dyadic gates

Local research note, 30 December 2026 UTC. **Author:** RuoyuLiu

Read [invert.pdf](invert.pdf). The main theorem concerns coherent fixed-order circuits with all auxiliary qubits restored to zero. It counts calls to the unknown qubit gate. The exact upper bound circuit has 16 auxiliary qubits and 36,427 total gates, counting seven oracle calls. The lower bound is independent of workspace size. A separate theorem covers extensions admitting clean reversal up to phase.

## Reproduction

Extract the archive and run Python 3.11 or later with assertions enabled. No external packages are needed.

~~~text
python -B verify.py
~~~

The entry point checks the SHA-256 manifest and runs the coefficient tests, the complete symbolic circuit test, and the one-third event check. The last script also tests the multi-rotation and query-weight examples in the accompanying Chinese volume. To inspect the seven-call circuit in time order, run the following command.

~~~text
python -B verify_synthesis_seven.py --gates
~~~

The finite tests complement the proofs. They do not establish the general lower bound by enumeration. The PDF is prebuilt. The TeX source uses standard math packages with optional local Times font files and a fallback for systems without them. No fonts are distributed.
