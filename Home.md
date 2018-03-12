# Known issues

1. segmentation fault in conda environment
    * caused by [buggy readline lib in conda](https://github.com/ContinuumIO/anaconda-issues/issues/455): 

      - Fix 1: `conda remove readline`
      - Fix 2: `use SCIP library that was built without readline`



# Roadmap

1. mid term
   * ~~more support for nonlinear expressions~~
   * more plug-ins: presolver, sepa, propagator
   * implement trans of Model

2. long term
   * support copy of Python plug-ins
