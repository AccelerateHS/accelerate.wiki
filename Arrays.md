This section covers ways in which to build arrays for use in Accelerate.

<h2 name="gettingdatain">Getting data in</h2>

### Converting from lists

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
