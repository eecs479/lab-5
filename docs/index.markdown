---
layout: spec
latex: true
---

<!-- # Lab 5: Oracles and Deutsch-Jozsa -->

Submit to Autograder by 11:55 pm Thu 2/19

[Starter Code](https://eecs479.github.io/lab-5/starter_code.zip)

[Qiskit Tutorials](https://docs.quantum.ibm.com/)

For this assignment you are to implement the provided functions in `lab_5.py`.
Your code must pass all the tests listed in `test.py`.
The autograder will confirm if you are getting the points for the test cases.
There are no hidden test cases.

## Creating Oracles

In lecture, we discussed the design of quantum oracles to implement 1-to-1 bit functions.
In this lab, you will extend this logic to implement a subset of the possible 2-to-1 bit functions:

- `ZERO`: always returns `0`
- `ONE`: always returns `1`
- `AND`: returns `a & b`
- `OR`: returns `a | b`
- `XOR`: returns `a ^ b`
- `XNOR`: returns `a ~^ b`

These oracles will each have 2 data qubits and 1 target qubit, thus a 2+1 oracle.
Following the convention from lecture, `q2` will hold the target, and `q1` and `q0` will hold the input data.
Specifically, each oracle circuit stores \(q_2 \oplus f(x)\) on `q2`.

Although not required for correct execution of the Deutsch-Jozsa algorithm, you should get in the habit of "uncomputing" any operations performed on the data qubits during calculation.
This will allow you to concatenate multiple quantum circuits together while preserving the input.
For example, rather than implementing a circuit this way:

![Placeholder: example oracle circuit that does not uncompute](assets/images/circ1.png)

which modifies the value on `q0` in addition to storing a result on `q1`,
you should switch the state back after the CNOT gate by adding an additional gate:

![Placeholder: example oracle circuit with uncompute](assets/images/circ2.png)

This stores the same result on `q1`, but reverts `q0` back to its original state in case we need to access it again.

For implementing each of the non-trivial functions, recall that we can implement `AND` by using the Toffoli (`CCX`) gate.
The target qubit will be flipped to a `1` if and only if both control qubits are `1`.
When combining this with a `NOT` operation, we can implement `OR` by using De Morgan's Law.

For `XOR` and `XNOR`, you may be tempted to build them using multiple `AND` and `OR` gates,
but there is a simpler implementation.
Try to think of an implementation of `XOR` that only uses 2 CNOT gates.

## Deutsch-Jozsa Algorithm

For the second part of lab, you will write a function that implements the Deutsch-Jozsa (DJ) algorithm for an arbitrary 2+1 oracle.

![deutsch](assets/images/circ3.png)

\(H^{\otimes n}\) is shorthand for applying `n` H gates, one on each qubit
(recall that applying multiple gates in parallel is represented by taking the tensor product of the individual matrices).

You must also implement a separate function which takes in an oracle that is guaranteed to be either balanced or constant, and returns `true` if it is balanced.
This function should operate by instantiating a DJ circuit, adding a measurement and simulating a single query to the oracle.
A measurement of anything other than `"0"` indicates the oracle is balanced.

Note: Qiskit will be deprecating the particular simulator used in this class.
It is fine for this semester, but it may produce a deprecation warning on the newest Qiskit version.
You can suppress these warnings by adding the following to your shell config:

```shell
export PYTHONWARNINGS="ignore::DeprecationWarning"
```

## Appendix

You may find the `to_gate()` and `append()` methods useful for this lab and future assignments.

`to_gate()` converts a circuit (such as a quantum oracle) into a single gate.
It is helpful for debugging and readability, since otherwise diagrams can get large.
You can give it an arbitrary display name by specifying the `label` parameter.

If you need to add a custom gate (or any other circuit) to the end of a circuit, you can use `append()`.
Run this method on the circuit you want to attach it to, passing in the gate as the first argument, and an array of the qubit indices you want to attach it to.

The example below creates a custom gate named `MyGate` and attaches it to a new circuit:

```python
qc = QuantumCircuit(2)
qc.x(0)
qc.cx(0, 1)
qc.x(0)
gate = qc.to_gate(label="MyGate")

qc = QuantumCircuit(2)
qc.h(0)
qc.append(gate, range(2))
qc.y(0)
print(qc)
```
