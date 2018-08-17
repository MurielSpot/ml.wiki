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

```
import tensorflow as tf

x = tf.constant([1.8, 2.2], dtype=tf.float32)
x = tf.cast(x, tf.int32)  # [1, 2], dtype=tf.int32

with tf.Session() as sess:
    print(sess.run(x))#[1 2]
```




