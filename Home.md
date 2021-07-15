This is, or better was, my first attempt of configurations files on _github_.
All files were copied or symlinked to there appropriate places and caused the following problems:
- when copied
  - before a commit I needed to check if the _outside_ file was changed and copy the (needed) changes back into the repo
  - after a pull I needed to check if the _outside_ file was changed (for a test or machine specific) before copying the repo files
- when symlinked
  - before a commit I needed to check if the changes where only for some temporary test
  - often pull requests failed as a temporary changes was not yet discarded or committed

Should there be a branch for each machine?

In the mean time I started experimenting with a literate configuration with _org babel_. But this doesn't solve the problems discussed here in case the tangled file is changed for a test.