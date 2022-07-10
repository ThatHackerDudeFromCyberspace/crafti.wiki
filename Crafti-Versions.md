Crafti versions are stored in the releases section with the changelogs between each version also being there  
Crafti also has nightly releases available [here](https://github.com/Bluebotlaboratories/crafti/actions/workflows/CI.yml), simply choose a successful build and download its build artifacts

Crafti releases are tagged with their version number, eg: v1.2  

Crafti pre-releases are different, however:  
v1.3-CR13PR2  

Which means:  
~~~
v1.3  -  Version 1.3  
CR    -  Crafti  
13    -  Version 1.3  
PR    -  The pre-release type (Pre-Release)  
2     -  Second pre-release  
~~~

Pre-releases before v1.3-CR13PR1 follow the old tagging scheme, however, the release title has been updated to use the new versioning scheme

Crafti has 3 types of pre-releases:
~~~
DB    - Development build, not usually publically released, has no version number like the other pre-release types (PR1, PR2, e.t.c.)
EP    - Experimental preview, very unstable, just for fun if you want to mess around with the new features
PR    - Pre-Release, somewhat fixed bleeding edge, probably a little buggy but not as bad as Experimental Previews
RC    - Release-Canidate, less buggy, ready for release if no bugs are round
~~~

All full releases have no version suffix, and are simply the version number, eg:  
v2.6.7-CR13RC1 would become v2.6.7 on release