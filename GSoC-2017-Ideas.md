## Improved Completion

Summary: We want Jupyter frontends (notebooks, IDE plugins, etc.) to have richer autocomplete information.

This work will span three projects:

* IPython or another well supported kernel like Julia, R, node.js, or Scala
* A frontend (nteract notebook and/or Hydrogen)
* `jupyter_client` - updates to the spec

### Motivation

With introspection in the kernels, we can create completions that are even more informative than the best static analysis tools in compiled languages. `autocomplete-plus` in Atom with Facebook's ObjectiveC tools provides a good bar:

![autocomplete-plus ObjC completion](https://cloud.githubusercontent.com/assets/69169/6793516/b5063a66-d182-11e4-8da4-41a66da4e0c7.png)

These tools are important because they allow our users to see and understand exactly what is going on without guesswork. Instead of requiring the user write some text and ask for an action to be performed on it, the interface should surface information when it is relevant. The user should never have to take an action blind or search for the information they need. 

As an example, this is an experimental prototype using Hydrogen and IJulia:

<img width="379" alt="screenshot 2015-07-13 17 49 00" src="https://cloud.githubusercontent.com/assets/597829/8679580/6e2d976a-2a29-11e5-8019-8e124f16e372.png">
<img width="237" alt="screenshot 2015-07-13 17 55 15" src="https://cloud.githubusercontent.com/assets/597829/8679588/75e32efc-2a29-11e5-8a6d-c583382ada4a.png">
<img width="403" alt="screenshot 2015-07-13 17 56 07" src="https://cloud.githubusercontent.com/assets/597829/8679592/796efa7e-2a29-11e5-835b-3800126abf64.png">

Note the live values in the right column of the variable completions.

This work has been started in the past in [jupyter/jupyter_client#51](https://github.com/jupyter/jupyter_client/issues/51).

## Sidecar

Bring in the nteract React components to rebuild [sidecar](https://github.com/nteract/sidecar).
