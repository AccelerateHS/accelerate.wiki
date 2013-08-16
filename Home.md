# An Embedded Language for Accelerated Array Computations

`Data.Array.Accelerate` defines an embedded language of array computations for high-performance computing in Haskell. Computations on regular, multi-dimensional arrays are expressed in the form of parameterised collective operations such as maps, reductions, and permutations. These computations are online-compiled and executed on a range of architectures.

 * [[Quick Tour]]
  * [Availability](wiki/Quick-Tour#wiki-availability)
  * [Installation](wiki/Quick-Tour#wiki-installation)
  * [Importing the library](wiki/Quick-Tour#wiki-importing-the-library)
  * [Arrays, shapes, and indices](wiki/Quick-Tour#wiki-arrays-shapes-and-indices)
  * [Embedded arrays](wiki/Quick-Tour#wiki-embedded-arrays)
  * [A stratified language](wiki/Quick-Tour#wiki-a-stratified-language)
  * [Example: dot product](wiki/Quick-Tour#wiki-simple-example)
 * [[Shapes]]
 * [[Arrays]]
  * [Array types](wiki/Arrays#wiki-array-types)
  * [Getting data in](wiki/Arrays#wiki-getting-data-in)
      * [Lists](wiki/Arrays#wiki-converting-from-lists)
      * [Data.Array.IArray](wiki/Arrays#wiki-converting-from-data-array-iarray)
      * [Data.Array.Repa](wiki/Arrays#wiki-converting-from-data-array-repa)
      * [Data.Vector.Storable](wiki/Arrays#wiki-converting-from-data-vector-storable)
      * [Low-level conversions](wiki/Arrays#wiki-low-level-conversions)
      * [Impure arrays](wiki/Arrays#wiki-impure-arrays)
 * [[The Accelerate language]]
 * [[Troubleshooting]]
  * [Importing and running](wiki/Troubleshooting#wiki-importing-and-running)
 * [[Developer's Guide]]
 * [[Release Procedure]]

## Benchmarks

 * [CUDA](wiki/CUDA-Benchmarks)
  * [Dot product](wiki/CUDA-Benchmarks#wiki-dot-product)
  * [Black-Scholes option pricing](wiki/CUDA-Benchmarks#wiki-black-scholes-option-pricing)
  * [N-Body simulation](wiki/CUDA-Benchmarks#wiki-n-body-simulation)


## External resources

 * Simon Marlow's book [Parallel and Concurrent Programming in Haskell](http://shop.oreilly.com/product/0636920026365.do) contains a chapter on Accelerate.

 * Simon Marlow recently taught a course on parallel & concurrent programming in Haskell at the _EDF/CEA/INRIA Summer School 2012, "Functional Programming for Parallel and Concurrent Applications"_. One of the lectures teaches GPU programming using Accelerate; check out his [slides](http://community.haskell.org/~simonmar/slides/cadarache2012/7 - accelerate.pdf) and accompanying [exercises](http://community.haskell.org/~simonmar/lab-exercises-cadarache.pdf) (page 14 onwards).

 * Ryan Newton describes the [meta-par](http://hackage.haskell.org/package/meta-par) library, and how to use Accelerate as part of a parallel program that uses both the CPU and GPU. See his blog post [here](http://parfunk.blogspot.com.au/2012/05/how-to-write-hybrid-cpugpu-programs.html).