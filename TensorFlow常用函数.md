* tf.cast
* tf.assign
* tf.eye
* tf.constant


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

## tf.eye
Aliases:
* tf.eye
* tf.linalg.eye

```
tf.eye(
    num_rows,
    num_columns=None,
    batch_shape=None,
    dtype=tf.float32,
    name=None
)
```
Construct an identity matrix, or a batch of matrices.

Args:
* num_rows: Non-negative int32 scalar Tensor giving the number of rows in each batch matrix.
* num_columns: Optional non-negative int32 scalar Tensor giving the number of columns in each batch matrix. Defaults to num_rows.
* batch_shape: A list or tuple of Python integers or a 1-D int32 Tensor. If provided, the returned Tensor will have leading batch dimensions of this shape.
* dtype: The type of an element in the resulting Tensor
* name: A name for this Op. Defaults to "eye".

Returns:
A Tensor of shape batch_shape + [num_rows, num_columns]

```
import tensorflow as tf

# Construct a batch of 3 identity matricies, each 2 x 3.
x = tf.eye(2,3,batch_shape=[1,3])

with tf.Session() as sess:
    sess.run(tf.global_variables_initializer())
    print("x\n",sess.run(x))
    print("x[0,:,:]\n",sess.run(x[0,:,:]))
    print("x[0,1,:]\n",sess.run(x[0,1,:]))
    print("x[0,1,0]\n",sess.run(x[0,1,0]))
```
```
输出：
x
 [[[[1. 0. 0.]
   [0. 1. 0.]]

  [[1. 0. 0.]
   [0. 1. 0.]]

  [[1. 0. 0.]
   [0. 1. 0.]]]]

x[0,:,:]
 [[[1. 0. 0.]
  [0. 1. 0.]]

 [[1. 0. 0.]
  [0. 1. 0.]]

 [[1. 0. 0.]
  [0. 1. 0.]]]

x[0,1,:]
 [[1. 0. 0.]
 [0. 1. 0.]]

x[0,1,0]
 [1. 0. 0.]
```

## tf.argmax
```
tf.argmax(
    input,
    axis=None,
    name=None,
    dimension=None,
    output_type=tf.int64
)
```
Returns the index with the largest value across axes of a tensor. (deprecated arguments)
SOME ARGUMENTS ARE DEPRECATED. They will be removed in a future version. Instructions for updating: Use the axis argument instead

Note that in case of ties the identity of the return value is not guaranteed.

Args:
* input: A Tensor. Must be one of the following types: float32, float64, int32, uint8, int16, int8, complex64, int64, qint8, quint8, qint32, bfloat16, uint16, complex128, half, uint32, uint64.
* axis: A Tensor. Must be one of the following types: int32, int64. int32 or int64, must be in the range [-rank(input), rank(input)). Describes which axis of the input Tensor to reduce across. For vectors, use axis = 0.
* output_type: An optional tf.DType from: tf.int32, tf.int64. Defaults to tf.int64.
* name: A name for the operation (optional).

Returns:
A Tensor of type output_type.

```
import tensorflow as tf

x = tf.Variable([[1,2,3],
                 [4,5,6],
                 [7,8,0]],tf.float32)
xi = tf.argmax(x,1)#axis=1时，比较每个数组里的值。

y=tf.Variable([[[11,22],[44,55],[66,77]],
               [[77,88],[99,10],[101,10]]],tf.float32)
yi=tf.argmax(y,0)#axis=0时，比较所有数组的大小，比较时比较的是数组对应位置的值，如果数组长度不一样，则比较数组和的大小。

with tf.Session() as sess:
    sess.run(tf.global_variables_initializer())
    print(sess.run(xi))
    print(sess.run(yi))

    '''
    [2 2 1]#x里，第一行最大的值在位置2，第二行在位置2，第三行在位置1.
    [1 1[1 0]]#y里，有两个大数组，形状都为x,x[x,x]，共六个值，
    #第一个值为位置1的数组更大，即77，第二个值位置1的数组更大，即88，
    #第四个值为位置0的数组更大，即55.
    '''
```

##tf.constant
```
tf.constant(
    value,
    dtype=None,
    shape=None,
    name='Const',
    verify_shape=False
)
```

Creates a constant tensor.
The resulting tensor is populated with values of type dtype, as specified by arguments value and (optionally) shape (see examples below).

The argument value can be a constant value, or a list of values of type dtype. If value is a list, then the length of the list must be less than or equal to the number of elements implied by the shape argument (if specified). In the case where the list length is less than the number of elements specified by shape, the last element in the list will be used to fill the remaining entries.
The argument shape is optional. If present, it specifies the dimensions of the resulting tensor. If not present, the shape of value is used.
If the argument dtype is not specified, then the type is inferred from the type of value.

```
import tensorflow as tf

sess = tf.InteractiveSession()

# 数据形状，选填，默认为value的shape，
# 设置时不得比value小，可以比value阶数、维度更高，超过部分按value提供最后一个数字填充。
# 函数里还有一个verify_shape，默认为false。
# verify_shape：是否验证value的shape和指定shape相符，若设为True则进行验证，不相符时会抛出异常
cons1 = tf.constant([1, 2, 3],tf.int32,shape=[2,3])

print(sess.run(cons1))
'''
[[1 2 3]
 [3 3 3]]
'''
```


