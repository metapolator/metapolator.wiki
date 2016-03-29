_This is an interaction design specification page by Peter Sikking, **m+mi works**, Berlin._

## import; principles of handling and user notification

Importing a ufo file into Metapolator should work _‘just like magic’_, but in reality that is (almost) impossible. This is simply because there is a set of preconditions for the data ufo to be acceptable, and beyond that the ufo itself can be corrupt or in an unknown format.

The important questions are:

* notify users of an error condition, or not?
* auto-repair an error condition, or not?
* admit and display (in a normal fashion) part-data with an error condition, or not?
* admit a corrupt file, or not?

These have to answered in a way that is **acceptable for the product** (Metapolator), **for users, and technologically** (developers). I.e. it is a classic interaction design challenge.

### notify users
Why should user care about errors? They do not care about anything technical, and from the product side it is understood that the data inside Metapolator is different than the ufos and on-curve splines outside.

Users care when—

1. the ‘black’ of each and every glyph of the imported result does not match that of the ufo;
* editing capabilities _in the Metapolator way_ are crippled for (part of) a glyph(s).

Then users want to know about it and be able to take action to undo either condition.

## import notes

* opens any zip
* unpacking zip can fail: bad zip file
* within zip can be a tree of (zipped) ufo folders
  * desirable to traverse this whole tree and load all ufos in them
  * later: ask which ones should be loaded
* read in ufo
  * ufo not valid
  * ufo version not supported
* ufo -> layers -> glyphset
  * one layer is the default
* there is an option to only load a subset (potential for optimisation when we _really_ need it)
* there can be lot for each import 
