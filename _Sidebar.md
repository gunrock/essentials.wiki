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
- [Gunrock Operators](https://github.com/gunrock/essentials/wiki/Gunrock-Operators)
- [Graph Algorithms](https://github.com/gunrock/essentials/wiki/Graph-Algorithms)
- Getting Essentials
  - [Essentials For Linux](https://github.com/gunrock/essentials/wiki/Essentials-For-Linux)
  - [Essentials For Windows](https://github.com/gunrock/essentials/wiki/Essentials-For-Windows)
  - [Essentials For Max OSX](https://developer.nvidia.com/nvidia-cuda-toolkit-developer-tools-mac-hosts)


## Experimentals
- [MGPU, Python, Docs](https://github.com/gunrock/essentials/wiki/@bkj-Essentials-Related-Repos) (needs review)
- [Boolmap Frontier](https://github.com/gunrock/essentials/blob/master/include/gunrock/framework/frontier/experimental/boolmap_frontier.hxx)
- [Hypergraphs](https://github.com/owensgroup/hypergraphs) (private)

## Developers
- [Modern C++ Features](https://github.com/gunrock/essentials/wiki/Modern-CPP-Features)
- [Programming Interface (API)](https://github.com/gunrock/essentials/wiki/API)
  - [`gunrock::graph_t`](https://github.com/gunrock/essentials/wiki/API#graph)
  - [`gunrock::operators::`](https://github.com/gunrock/essentials/wiki/API#operator)
  - [`gunrock::frontier_t`](https://github.com/gunrock/essentials/wiki/API#frontier)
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
- [PageRank: PageRank: From `networkx` to `gunrock essentials`](https://github.com/gunrock/essentials/wiki/PageRank:-From-%60networkx%60-to-%60gunrock-essentials%60)
- How to write parallel operators
- How to add a new graph representation
- How to add a new frontier representation
- [How to add multiple GPU support](https://github.com/gunrock/essentials/discussions/70)
- [How to bind an application to python](https://github.com/bkj/python_essentials)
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

### Random, weird or fun things
- [Writing sparse-matrix dense-vector multiplication using graphs](https://github.com/gunrock/essentials/discussions/71)
- [Variadic Inheritance](https://gist.github.com/neoblizz/254fc21a137346591f0b99e77b7469d2)
- [Polymorphic-Virtual (Diamond) Inheritance](https://gist.github.com/neoblizz/a61709e78a51ab7be622298f5f6fa5b4)
- [Need for custom copy constructor](https://gist.github.com/neoblizz/0a7dcebac76ab6c703d502b70e18a2e2)
- [CUDA-enabled `std::shared_ptr`](https://github.com/gunrock/essentials/blob/master/unittests/shared_ptr/test_shared_ptr.cu)

## Continuous integration (CI)
- [Ubuntu`-latest`](https://github.com/gunrock/essentials/actions/workflows/ubuntu.yml)
- [Windows`-latest`](https://github.com/gunrock/essentials/actions/workflows/windows.yml)
- Doxygen
- [Code Quality](https://github.com/gunrock/essentials/actions/workflows/codeql-analysis.yml)