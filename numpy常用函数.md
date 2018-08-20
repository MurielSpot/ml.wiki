* 随机数
    * numpy.random.random(size=None)
    * numpy.random.rand(d0, d1, ..., dn)
    * numpy.random.seed(seed=None)
    * numpy.random.RandomState(seed=None)

## numpy.random.random(size=None)
Return random floats in the half-open interval [0.0, 1.0).

Results are from the “continuous uniform” distribution over the stated interval. To sample Unif[a, b), b > a multiply the output of random_sample by (b-a) and add a:

(b - a) * random_sample() + a
Parameters:	
* size : int or tuple of ints, optional
Output shape. If the given shape is, e.g., (m, n, k), then m * n * k samples are drawn. Default is None, in which case a single value is returned.

Returns:	
* out : float or ndarray of floats
Array of random floats of shape size (unless size=None, in which case a single float is returned).

```
import numpy as np

x=np.random.random()
# (b - a) * random_sample() + a，可以用来取到[a,b)范围内的值。
y=np.multiply((100-10),np.random.random((3,3)))+10

print(x)
print(y)

'''
0.5952583452955054
[[17.58429629 59.02463976 53.6461121 ]
 [37.03885257 28.90385806 51.09457366]
 [83.01097612 66.1228817  14.18138882]]
'''
```

## numpy.random.rand(d0, d1, ..., dn)
Random values in a given shape.

Create an array of the given shape and populate it with random samples from a uniform distribution over [0, 1).

Parameters:	
* d0, d1, …, dn : int, optional
The dimensions of the returned array, should all be positive. If no argument is given a single Python float is returned.

Returns:	
* out : ndarray, shape (d0, d1, ..., dn)
Random values.

```
import numpy as np

print(np.random.rand())
#print(np.random.rand([2,3]))不能这样写
print(np.random.rand(2,2))
print(np.random.rand(2,2,3))

'''输出：
0.1218575009647963

[[0.30678654 0.8458272 ]
 [0.85886066 0.31201476]]

[[[0.39380715 0.73829468 0.58645726]
  [0.38778235 0.44702276 0.60092384]]
 [[0.28570171 0.36666871 0.17261848]
  [0.82061193 0.98678864 0.17342595]]]
'''
```

## numpy.random.seed(seed=None)
Seed the generator.

This method is called when RandomState is initialized. It can be called again to re-seed the generator. For details, see RandomState.

Parameters:	
* seed : int or 1-d array_like, optional
Seed for RandomState. Must be convertible to 32 bit unsigned integers.

## class numpy.random.RandomState(seed=None)
Container for the Mersenne Twister pseudo-random number generator.

RandomState exposes a number of methods for generating random numbers drawn from a variety of probability distributions. In addition to the distribution-specific arguments, each method takes a keyword argument size that defaults to None. If size is None, then a single value is generated and returned. If size is an integer, then a 1-D array filled with generated values is returned. If size is a tuple, then an array with that shape is filled and returned.

Compatibility Guarantee A fixed seed and a fixed series of calls to ‘RandomState’ methods using the same parameters will always produce the same results up to roundoff error except when the values were incorrect. Incorrect values will be fixed and the NumPy version in which the fix was made will be noted in the relevant docstring. Extension of existing parameter ranges and the addition of new parameters is allowed as long the previous behavior remains unchanged.

Parameters:	
seed : {None, int, array_like}, optional
Random seed used to initialize the pseudo-random number generator. Can be any integer between 0 and 2**32 - 1 inclusive, an array (or other sequence) of such integers, or None (the default). If seed is None, then RandomState will try to read data from /dev/urandom (or the Windows analogue) if available or seed from the clock otherwise.

```
import numpy as np

# Random generator
# 随机数种子
x=np.random.RandomState(1)
rx=x.rand(2,2)
print(rx)

x=np.random.RandomState(2)
print(x.rand(2,2))

x=np.random.RandomState(1)
print(x.rand(2,2))

'''输出：
[[4.17022005e-01 7.20324493e-01]
 [1.14374817e-04 3.02332573e-01]]

[[0.4359949  0.02592623]
 [0.54966248 0.43532239]]

[[4.17022005e-01 7.20324493e-01]
 [1.14374817e-04 3.02332573e-01]]
'''
```
## 
