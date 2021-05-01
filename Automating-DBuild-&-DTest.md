While the focus of this documentation is interactive used of DBuild/DTest in the Dyalog session, they can also be used in unattended mode (automated testing or build-processes with CI-Tools).

The easiest way to do that without any more tools I by launching Dyalog with the commandline-parameter "lx=⎕SE.UCMD'DBuild {myfile}.dyalogbuild". (Because of the ⎕-symbol, this will only work with Unicode-Interpreters.)
Note that this will require a v18 interpreter.

A method to do the same with any interpreters from v12 onwards will be documented and made available shortly. (May 2021)