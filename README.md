# BenchmarkControlProblems

This is OpenSees implementation of Ohtori et al Nonlinear Benchmark Control Problem (https://ascelibrary.org/doi/10.1061/%28ASCE%290733-9399%282004%29130%3A4%28366%29). The model has been checked and found to have a similar eigenvalues number with Ohtori simulation (and previous simulation). However, it must be noted that the OpenSees model may have little bit smaller stifness due to the usage of Fiber Section. To reduce the amount of DOFs on the system, in the model.tcl file for each building, splice is not modeled.

Ohtori Nonlinear Benchmark Control Problem are based on SAC Phase II Building Design.

## License

This repository is licensed under the BSD 3-Clause License. See [LICENSE](LICENSE) for details.
