# Known issues

1. segmentation fault in conda environment
  * caused by [buggy readline lib in conda](https://github.com/ContinuumIO/anaconda-issues/issues/455): 

    Fix: `conda remove readline`

# Roadmap

1. short term
  * [LICENSE](https://github.com/SCIP-Interfaces/PySCIPOpt/issues/4)

2. long term
  * more support for nonlinear expressions
  * more plug-ins: presolver, sepa, propagator
  * implement trans of Model

3. far, far future
  * support copy of Python plug-ins
