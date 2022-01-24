## Summary so far

* My branch is `md`, it is based on harpocrates' commits in the main Haddock repo. It works on a minimal example (see below).

* The issue: https://github.com/haskell/haddock/issues/794

* How to run. 

  - Checkout the `md branch`.

  - Make sure your GHC is 9.2. Make sure it's available under `ghc-9.2` or change `with-compiler` field in `cabal.project` to e.g. `ghc`.

  - Create an example file under e.g. `md-test/Mark.hs`. (A simple example is given in the OP on the issue.)

  - `cabal run haddock -- -h md-test/Mark.hs -o md-test`.

## Next steps

* Rn the branch has support for MD exclusively -- the old format won't be recognized. This is probably the first thing to fix.

  - The idea is outlined by harpocrates in [this comment][mdoption]:

    > I can add a module-level flag similar to the module-level hide option. As a first step, you could have {-# OPTIONS_HADDOCK markdown #-} at the top of your file.

* Less pressing: discuss whether we want full GH-flavoured MD (`commonmark-extensions` [supports it][gfm]). I say we do.

* What's up with dependency footprint? Do we need to "vendor" (parts of) `commonmark-extensions`?
  - Update as of Jan 2022: GHC devs seems to be leaning towards depending on `commonmark`.

* Add tests.

[mdoption]: https://github.com/haskell/haddock/issues/794#issuecomment-378997734
[gfm]: https://hackage.haskell.org/package/commonmark-extensions-0.2.2.1/docs/Commonmark-Extensions.html#v:gfmExtensions