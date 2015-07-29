# The AST #


# Data transfer #

We are very limited in the way we can stream data from host memory into the device. If we are performing a natural sequence computation (elements are computed one at a time, not in chunks), it's fairly straightforward. However, if we want to perform a chunked sequence computation, we need to transfer the data in bulk.

Currently, our "use-lazy" optimisation allows us to load many slices of an array in at once. This works, but it has the following disadvantages:
  *  As CUDA only supports strided copies of either a 2D or 3D array, it's hard to work with arrays of higher dimensions. We do our best to minimise the number of copies necessary, but it is possible to construct pathological cases where every element of a chunk is copied separately.
  *  We can only load slices of an array, not subarrays. For example, it would be nice to be able split a matrix up into submatrices.
  * CUDA has a maximum pitch (the width of the source array) for all its strided copy functions. This seems to be 2GB on most hardware.

The basic idea for fixing this is to introduce a new sequence operation:

```haskell
subarrays :: (Shape sh, Elt e, sh :<= DIM3)
          => Exp sh
          -> Array sh e
          -> Seq [Array sh e]
```

To explain how this works, it's best to view an example. 

Supposing we have this array that we want to extract 25 submatrices from, in the order given.

![](https://docs.google.com/drawings/d/1CG2W7Ky0Fw2Ww5TimXghLA0xUnKwB6fv7470BOBBoOc/pub?w=234&amp;h=229)

If we're dealing with a natural sequence, then it's just a straightforward 2D `memcpy` for each subarray. If the sequence is chunked, however, we need to do some extra work. Supposing the ideal chunk size contained 3 of the the submatrices, the first chunk could be copied with one call to a 2D `memcpy`.

![](https://docs.google.com/drawings/d/1Lwaw3AUJRBfgQMKzEnb_M0sEON2dILjLXYvgP6-nEDQ/pub?w=234&amp;h=229)

However, the 2nd chunk goes over 2 columns. The only way to resolve this is to do 2 `memcpy`s like so:

![](https://docs.google.com/drawings/d/1nF-Vn4zE5G2-zrhY2vJI3p4PIvNMi8qbCEYgfZDw_x8/pub?w=234&amp;h=229)

Provided the chunk size is less than the height of the array, we can always copy a chunk with no more than 2 `memcpy`s. If the chunk size is more than the height of the array, we have extra problems. 

Take this different example. Supposing the chunk size contained 7 subarrays, we would need to transfer the first and second chunks as shown in these diagrams.

![](https://docs.google.com/drawings/d/17NSw8SNYCVOozQ0BBBypAc8J9FRbJAsJuUm_VmJMb34/pub?w=283&amp;h=125)

![](https://docs.google.com/drawings/d/1nAGGTD8I-6cTN3ULv-tJAQf9tYg-HH-80A9sjhc-n3o/pub?w=283&amp;h=125)

In general, our chunks will always contain three components, which we'll call the head, body, and tail. Each of these need to be transferred separately. In addition, the body is not always in the form we want it. It is entirely possible that it will straddle two whole columns, as in the 2nd chunk. Because our nested array representation is all subarrays concatenated along the outer dimension, transferring the body is going to produce an incorrect ordering. This is trivially solved by an extra permutation, which, if fused into the rest of the computation, should not cause any more overhead than needed.

Using this technique we can always do a chunked transfer in at most 3 `memcpy`s and with one potential permutation. Slicing up an array is simply a more specific form of subarray extraction, so this subsumes that (at least for arrays of DIM3 or lower).

In the case of 3 dimensional arrays, this technique requires 5 `memcpy`s and 3 permutations. Conceptually, it should generalize to any dimension, but I don't think there is any benefit in trying to write a rank polymorphic implementation due to CUDA's restrictions.

### Implementation

TODO: Backend is oblivious. Algorithm is implemented in accelerate and injected during vectorisation.