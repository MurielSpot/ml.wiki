## tf.cast
```
tf.cast(
    x,
    dtype,
    name=None
)
```

Casts a tensor to a new type.
The operation casts `x` (in case of Tensor) or `x.values` (in case of SparseTensor) to `dtype`.

Args:
* x: A Tensor or SparseTensor of numeric type. It could be uint8, int8, uint16, int16, int32, int64, float16, float32, float64, complex64, complex128, bfloat16.
* dtype: The destination type. The list of supported dtypes is the same as x.
* name: A name for the operation (optional).

Returns:
A Tensor or SparseTensor with same shape as x and same type as dtype.

Raises:
TypeError: If x cannot be cast to the dtype.

```
import tensorflow as tf

x = tf.constant([1.8, 2.2], dtype=tf.float32)
x = tf.cast(x, tf.int32)  # [1, 2], dtype=tf.int32

with tf.Session() as sess:
    print(sess.run(x))#[1 2]
```




