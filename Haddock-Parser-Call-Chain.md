_My attempt at understanding how the Haddock parser gets called_

```
  haddock                              (haddock-api/src/Haddock.hs)
    haddockWithGhc                     (haddock-api/src/Haddock.hs)
      readPackagesAndProcessModules    (haddock-api/src/Haddock.hs)
        processModules                 (haddock-api/src/Haddock/Interface.hs)
          createIfaces                 (haddock-api/src/Haddock/Interface.hs)
            plugin                     (haddock-api/src/Haddock/Interface.hs)
              processModule1           (haddock-api/src/Haddock/Interface.hs)
                createInterface1       (haddock-api/src/Haddock/Interface/Create.hs)
```

The last one calls a bunch of module-local functions that call the parser (the most
notable such function is mkMaps). "Call parser" means call any of functions exported from

```
-- haddock-api/src/Haddock/Interface/LexParseRn.hs
module Haddock.Interface.LexParseRn
  ( processDocString
  , processDocStringParas
  , processDocStrings
  , processModuleHeader
  ) where ...
```

This is not the actual parser though: these functions mostly forward to
functions in the actual parser:

```
-- haddock-library/src/Documentation/Haddock/Parser.hs
module Documentation.Haddock.Parser (
  parseString,
  parseParas,
  overIdentifier,
  toRegular,
  Identifier
) where
```

A notable difference between interfaces of the actual parser and LexParseRn-functions is
that the latter take DynFlags. Maybe we could sneak parser parameters there. Or maybe we
need to extend the interface of LexParseRn-functions to be able to call the right parser
(Haddock or Markdown)…

 