The following are a variety of operators we support within Gunrock (`gunrock/essentials`), and a short description explaining the intended use. You can find lots of examples of these operators being used to implement the [graph algorithms](https://github.com/gunrock/essentials/wiki/Graph-Algorithms) within the library's source code (see: [`essentials/include/gunrock/algorithms/`](https://github.com/gunrock/essentials/tree/master/include/gunrock/algorithms).)

| Operator        | Namespace          | Description | Examples |             |   |
|-----------------|--------------------|-------------|----------|-------------|---|
| Advance         | `advance::`        |             |          | CUDA        |   |
| Filter          | `filter::`         |             |          | CUDA        |   |
| Batch           | `batch::`          |             |          | std::thread |   |
| For             | `for::`            |             |          | CUDA        |   |
| Neighbor Reduce | `neighborreduce::` |             |          | CUDA        |   |
| Uniquify        | `uniquify::`       |             |          | CUDA        |   |