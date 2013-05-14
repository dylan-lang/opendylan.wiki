After [[Merge Runtimes]], we'd like to be able to have a flag that can correctly swap between the Boehm GC and the MPS GC.

This should mostly work already, but there are probably small things broken or in need of repair.

At the end of this, both the Boehm GC and the MPS GC should work with the C, LLVM and HARP compiler backends.
