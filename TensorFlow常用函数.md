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

## tf.assign
```
tf.assign(
    ref,
    value,
    validate_shape=None,
    use_locking=None,
    name=None
)
```

Update 'ref' by assigning 'value' to it.
This operation outputs a Tensor that holds the new value of 'ref' after the value has been assigned. This makes it easier to chain operations that need to use the reset value.

Args:
* ref: A mutable Tensor. Should be from a Variable node. May be uninitialized.
* value: A Tensor. Must have the same type as ref. The value to be assigned to the variable.
* validate_shape: An optional bool. Defaults to True. If true, the operation will validate that the shape of 'value' matches the shape of the Tensor being assigned to. If false, 'ref' will take on the shape of 'value'.
* use_locking: An optional bool. Defaults to True. If True, the assignment will be protected by a lock; otherwise the behavior is undefined, but may exhibit less contention.
* name: A name for the operation (optional).

Returns:
A Tensor that will hold the new value of 'ref' after the assignment has completed.

```
# 例子，仔细看assign的用法，rel那个参数的位置，会被value参数赋值，整个assign函数返回的值也会等于value的值。
def test_1():
    a = tf.Variable([10, 20])
    b = tf.assign(a, [20, 30])
    c = a + [10, 20]
    with tf.Session() as sess:
        sess.run(tf.global_variables_initializer())
        print("test_1 run a : ",sess.run(a)) # => [10 20] 
        print("test_1 run c : ",sess.run(c)) # => [10 20]+[10 20] = [20 40] 因为b没有被run所以a还是[10 20]
        print("test_1 run b : ",sess.run(b)) # => ref:a = [20 30] 运行b，对a进行assign
        print("test_1 run a again : ",sess.run(a)) # => [20 30] 因为b被run过了，所以a为[20 30]
        print("test_1 run c again : ",sess.run(c)) # => [20 30] + [10 20] = [30 50] 因为b被run过了，所以a为[20,30], 那么c就是[30 50]


def test_2():
    a = tf.Variable([10, 20])
    b = tf.assign(a, [20, 30])
    c = b + [10, 20]
    with tf.Session() as sess:
        sess.run(tf.global_variables_initializer())
        print(sess.run(a)) # => [10 20] 
        print(sess.run(c)) # => [30 50] 运行c的时候，由于c中含有b，所以b也被运行了
        print(sess.run(a)) # => [20 30]
```
