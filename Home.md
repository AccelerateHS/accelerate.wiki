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
