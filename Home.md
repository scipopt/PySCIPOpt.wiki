# Known issues

1. segmentation fault in conda environment
  * caused by buggy readline lib in conda: 

    Fix: `conda remove readline`

# Roadmap

1. short term
  * [LICENSE](https://github.com/SCIP-Interfaces/PySCIPOpt/issues/4)
  * [only one package, always including Ipopt](https://github.com/SCIP-Interfaces/PySCIPOpt/issues/5)

2. long term
  * more support for nonlinear expressions
  * more plug-ins: presolver, sepa, propagator
  * implement trans of Model

3. far, far future
  * support copy of Python plug-ins
