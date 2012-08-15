Guide to making a new release of Accelerate and associated packages onto [Hackage](http://hackage.haskell.org/packages/hackage.html).

TODO: ...

 * tag & branch, then on branch;
 * edit cabal files to put upper limits on package deps
 * clean build (preferably using something like cabal-dev for a clean env., go get a coffee)
 * rerun the tests; update docs & wiki for any failing tests
 * add a "new in x:" bullet point to accelerate.cabal (prune the very old?)