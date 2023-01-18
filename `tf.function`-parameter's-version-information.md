Parameter | [TF v2.11](https://www.tensorflow.org/versions/r2.11/api_docs/python/tf/function) | [TF v2.10](https://www.tensorflow.org/versions/r2.10/api_docs/python/tf/function)| [TF v2.9](https://www.tensorflow.org/versions/r2.9/api_docs/python/tf/function) | [TF v2.8](https://www.tensorflow.org/versions/r2.8/api_docs/python/tf/function) | [TF v2.7](https://www.tensorflow.org/versions/r2.7/api_docs/python/tf/function) | [TF v2.6](https://www.tensorflow.org/versions/r2.6/api_docs/python/tf/function) | [TF v2.5](https://www.tensorflow.org/versions/r2.5/api_docs/python/tf/function) | [TF v2.4](https://www.tensorflow.org/versions/r2.4/api_docs/python/tf/function)| [TF v2.3](https://www.tensorflow.org/versions/r2.3/api_docs/python/tf/function) [TF v2.2](https://www.tensorflow.org/versions/r2.2/api_docs/python/tf/function) [TF v2.1](https://www.tensorflow.org/versions/r2.1/api_docs/python/tf/function) | [TF v2.0](https://www.tensorflow.org/versions/r2.0/api_docs/python/tf/function)
:--- | :----: | :----: | :----: | :----: | :----:| :----:| :----:| :----: | :----: | :----:
`func` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
`input_signature` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
`autograph` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
`jit_compile` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌
`reduce_retracing` | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌
`experimental_implements` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌
`experimental_autograph_options` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
`experimental_relax_shapes` | Deprecated (use `reduce_retracing`) | Deprecated (use `reduce_retracing`) | Deprecated (use `reduce_retracing`) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔
`experimental_compile` | Deprecated (use `jit_compile`) | Deprecated (use `jit_compile`) | Deprecated (use `jit_compile`) | Deprecated (use `jit_compile`) | Deprecated (use `jit_compile`) | Deprecated (use `jit_compile`) | Deprecated (use `jit_compile`) | ✔ | ✔ | ❌
`experimental_follow_type_hints` | Deprecated (no replacement) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌