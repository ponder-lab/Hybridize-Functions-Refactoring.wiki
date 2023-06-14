## TF2 APIs That Create New Tensors

Generator | Main Alias | Description
-- | -- | --
[tf.Tensor](https://www.tensorflow.org/versions/r2.9/api_docs/python/tf/Tensor) | | A [tf.Tensor](https://www.tensorflow.org/versions/r2.9/api_docs/python/tf/Tensor) represents a multidimensional array of elements.
[tensorflow.python.framework.ops.Tensor](https://github.com/tensorflow/tensorflow/blob/v2.9.3/tensorflow/python/framework/ops.py#L292-L1044) | |
[tf.sparse.SparseTensor](https://www.tensorflow.org/versions/r2.9/api_docs/python/tf/sparse/SparseTensor) | [tf.SparseTensor](https://github.com/tensorflow/tensorflow/blob/v2.9.3/tensorflow/python/framework/sparse_tensor.py#L42) | Represents a sparse tensor.
[tensorflow.python.framework.sparse_tensor.SparseTensor](https://github.com/tensorflow/tensorflow/blob/v2.9.3/tensorflow/python/framework/sparse_tensor.py#L42-L282)
[tf.ones](https://www.tensorflow.org/versions/r2.9/api_docs/python/tf/ones) | | Creates a tensor with all elements set to one (1).
[tensorflow.python.ops.array.ops.ones](https://github.com/tensorflow/tensorflow/blob/v2.9.3/tensorflow/python/ops/array_ops.py#L3238-L3291) | |
[tf.fill](https://www.tensorflow.org/versions/r2.9/api_docs/python/tf/fill) | | Creates a tensor filled with a scalar value.