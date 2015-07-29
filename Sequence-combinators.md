## The AST ##


## Data transfer ##

We are very limited in the way we can stream data from host memory into the device. If we are performing a natural sequence computation (elements are computed one at a time, not in chunks), it's fairly straightforward. However, if we want to perform a chunked sequence computation, we need to transfer the data in bulk.

Currently, our "use-lazy" optimisation allows us to load many slices of an array in at once. This works, but it has the following disadvantages:
  *  As CUDA only supports strided copies of either a 2D or 3D array, it's hard to work with arrays of higher dimensions. We do our best to minimise the number of copies necessary, but it is possible to construct pathological cases where we end up copying every element of a chunk separately.
  *  We can only load slices of an array, not subarrays. For example, it would be nice to be able split a matrix up into submatrices.
  * CUDA has a maximum pitch (the width of the source array) for all its strided copy functions. This seems to be 2GB on most hardware.

The basic idea for fixing this is to introduce a new sequence operation:

```haskell
subarrays :: (Shape sh, Elt e, sh :<= DIM3)
          => Exp sh
          -> Array sh e
          -> Seq [Array sh e]
```

![](https://docs.google.com/drawings/d/1CG2W7Ky0Fw2Ww5TimXghLA0xUnKwB6fv7470BOBBoOc/pub?w=234&amp;h=229)

![](https://docs.google.com/drawings/d/1Lwaw3AUJRBfgQMKzEnb_M0sEON2dILjLXYvgP6-nEDQ/pub?w=234&amp;h=229)

![](https://docs.google.com/drawings/d/1nF-Vn4zE5G2-zrhY2vJI3p4PIvNMi8qbCEYgfZDw_x8/pub?w=234&amp;h=229)

![](https://docs.google.com/drawings/d/17NSw8SNYCVOozQ0BBBypAc8J9FRbJAsJuUm_VmJMb34/pub?w=283&amp;h=125)

![](https://docs.google.com/drawings/d/1nAGGTD8I-6cTN3ULv-tJAQf9tYg-HH-80A9sjhc-n3o/pub?w=283&amp;h=125)