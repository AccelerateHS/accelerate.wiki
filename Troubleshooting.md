A catalogue of installation and usage tips & tricks.

<h2><a name="importing-and-running" class="anchor" href="#importing-and-running"><span class="mini-icon mini-icon-link"></span></a>Importing and running</h2>

 1. `can't load .so/.DLL for: libcudart.so` or `dyld: Library not loaded: @rpath/libcudart.dylib`

    GHC can not find where you have installed the CUDA libraries. Make sure you have correctly set your `PATH` and `LD_LIBRARY_PATH` as described in [installation](Quick-Tour#wiki-installation).
