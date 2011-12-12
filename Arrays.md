This section covers ways in which to build arrays for use in Accelerate.

<h2 name="gettingdatain">Getting data in</h2>

### Converting from lists

You can create Accelerate arrays in many ways, for example, from a regular
Haskell list using the following function:

```haskell
fromList :: (Shape sh, Elt e) => sh -> [e] -> Array sh e
```

This will generate a multidimensional array by consuming elements from the list
and adding them to the array in row-major order --- that is, the right-most
index of the `Shape` type will change most rapidly.

Note that we will often need to add an explicit type signature to our arrays to
help the type checker along, unless this can be deduced from the surrounding
context.

```
Prelude Data.Array.Accelerate> fromList (Z:.10) [0..]

<interactive>:0:1:
    No instance for (Shape (Z :. head0))
      arising from a use of `fromList'
    Possible fix: add an instance declaration for (Shape (Z :. head0))
    In the expression: fromList (Z :. 10) [0 .. ]
    In an equation for `it': it = fromList (Z :. 10) [0 .. ]
(0.00 secs, 1653448 bytes)

Prelude Data.Array.Accelerate> fromList (Z:.10) [0..] :: Array DIM1 Float
Array (Z :. 10) [0.0,1.0,2.0,3.0,4.0,5.0,6.0,7.0,8.0,9.0]
```

Accelerate will often attempt to intimidate you with scary type errors, but
persist and ye shall be rewarded.

We can also generate multidimensional arrays in this fashion

```
Prelude Data.Array.Accelerate> fromList (Z:.2:.5) [1,1,1,1,1,2,2,2,2,2] :: Array DIM2 Int
Array (Z :. 2 :. 5) [1,1,1,1,1,2,2,2,2,2]
```

This creates a two-dimensional array with two rows of five elements each, the
first row consisting entirely 1's and the second row of 2's.


### Converting form `Data.IArray`

### Converting from `Data.Vector`

### Impure arrays

On the Haskell side, arrays can be created and operated on in a mutable fashion,
using destructive updates as in an imperative language. Once all operations are
complete, the mutable array can be frozen and the pure immutable array lifted
into Accelerate.

Mutable arrays combined with freezing are quite useful for initialising arrays
using data from the outside world.

For example, to fill an array we:

 * allocate an empty mutable `IArray` of size `n`
 * destructively update the cells using a generator function
 * freeze the `IArray` and convert to an Accelerate array

Here we initialise a mutable unboxed vector, fill it with randomly generated
values, then convert the result into an Accelerate array.

```haskell
{-# LANGUAGE BangPatterns, FlexibleContexts, ScopedTypeVariables #-}

import System.Random.MWC
import Data.Array.IO                            ( IOUArray )
import Data.Array.Unboxed                       ( IArray, UArray )
import Data.Array.MArray                        as M
import Data.Array.Accelerate                    as A

randoms
  :: forall e. (Variate e, Elt e, MArray IOUArray e IO, IArray UArray e)
  => GenIO
  -> Int
  -> IO (A.Array DIM1 e)
randoms gen n = do
  m     <- M.newArray_ (0,n-1)
  m'    <- fill m 0
  return $ A.fromIArray m'
  where
    fill :: IOUArray Int e -> Int -> IO (UArray Int e)
    fill !m !i
      | i < n     = do v <- uniform gen
                       M.writeArray m i v
                       fill m (i+1)
      | otherwise = M.unsafeFreeze m
```

<h2 name="lowlevelconversions">Low-level conversions</h2>

TODO: using the `accelerate-io` package to read from pointers and ByteStrings.
