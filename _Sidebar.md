## Essentials
- [Overview](https://github.com/gunrock/essentials/wiki/Overview)
- [Publications](https://github.com/gunrock/essentials/wiki/Publications)
- [Presentations](https://github.com/gunrock/essentials/wiki/Presentations)
- [Copyright and License](https://github.com/gunrock/essentials/blob/master/LICENSE)
- Developers and Contributors
  - [Essentials](https://github.com/gunrock/essentials/graphs/contributors)
  - [Gunrock](https://github.com/gunrock/gunrock/graphs/contributors)

## Getting Started
- [Programming Model](https://github.com/gunrock/essentials/wiki/Programming-Model)
- [Graph Algorithms](https://github.com/gunrock/essentials/wiki/Graph-Algorithms)
- Getting Essentials
  - [Essentials For Linux](https://github.com/gunrock/essentials/wiki/Essentials-For-Linux)
  - [Essentials For Windows](https://github.com/gunrock/essentials/wiki/Essentials-For-Windows)
  - [Essentials For Max OSX](https://developer.nvidia.com/nvidia-cuda-toolkit-developer-tools-mac-hosts)


## Experimentals
- [MGPU, Python, Docs](https://github.com/gunrock/essentials/wiki/@bkj-Essentials-Related-Repos) (needs review)
- [Boolmap Frontier](https://github.com/gunrock/essentials/tree/boolmap) branch

## Developers
- [Programming Interface (API)](https://github.com/gunrock/essentials/wiki/API)
  - [Graph](https://github.com/gunrock/essentials/wiki/API#graph)
- [Style Guide](https://github.com/gunrock/essentials/wiki/Style-Guide)
- [Understanding the **code structure**](https://github.com/gunrock/essentials/wiki/Code-Structure)
- [Git Workflow](https://github.com/gunrock/essentials/wiki/Git-Workflow)

### Debugging, Profiling and Testing
- Debugging with `cuda-memcheck` and `cuda-gdb`
- Profiling with NVIDIA Nsight Systems and Compute
- Unit testing with GoogleTests
- Performance analysis
- Continuous Integration (CI)

### Tutorials
- [How to write a new graph algorithm](https://github.com/gunrock/essentials/wiki/How-to-write-a-new-graph-algorithm-(w---cmake))
- How to write parallel operators
- How to add a new graph representation
- How to add a new frontier representation
- How to add multiple GPU support
- How to bind an application to python
- [How to use `thrust`/`cub`](https://docs.nvidia.com/cuda/thrust/index.html)

### Design Choices
- Graph Abstraction
- Frontier Abstraction
- Allocating Data for an Algorithm

### Utilities and Tools
- Visual Studio Code
- Sparse-formats
- Sparse matrices loaders

### Performance Optimizations
- Load balancing
- Frontier Re-sizing
- Fused Kernels
- Self-Manage Frontiers

### Random, fun things
- [Writing sparse-matrix dense-vector multiplication using graphs](https://github.com/gunrock/essentials/discussions/71)