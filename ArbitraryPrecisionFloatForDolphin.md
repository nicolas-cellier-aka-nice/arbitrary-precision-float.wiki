# Introduction #

ArbitraryPrecisionFloat is available in Dolphin Smalltalk under the form of a single package.


# Details #

What do you need to play with ArbitraryPrecisionFloat in Dolphin ?
  * Dolphin version 5.1 or X6 http://www.object-arts.com/
  * the Dolphin package ArbitraryPrecisionFloat.pac downloadable from this site

Tests are in a separate package named ArbitraryPrecisionFloatTests.pac.

Note that there is a bug (#2285) in quoAndRem: primitive for large integers that prevent the tests to correctly pass (check for thread "LargeInteger strange results" in comp.lang.smalltalk.dolphin in November 2010 i.e. https://groups.google.com/forum/#!topic/comp.lang.smalltalk.dolphin/MACVqm88XRA)
