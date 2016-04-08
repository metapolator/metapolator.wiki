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

## _work-in-progress_ interaction of the import process

1. Import ufo shows a file dialog that only allows to pick zip files;
* the moment a zip file is selected—file dialog closes—is the moment the user feedback of the import process starts—
  * the location where the imports process _lives_ is the master section _(one or more masters are being created by this import)_; **all import feedback** takes place here;
  * feedback is in the form of a new item in the master list, a **feedback item** , completely filled with ‘spinning indefinite’ progress feedback and a Cancel button/link—that cancels, immediately, the import;
  * if the import is **performed in a separate thread**, the rest of Metapolator can be **available to keep working** for users.
* when we support it: when more than one ufo is stored in the zip, we create an extra feedback item for every extra extra ufo in the zip;
* errors during this section of the import are of the bad-zip or bad-ufo kind and can be dealt with by a simple error dialog—which is shown the moment the corresponding feedback item disappears from the master section;
* 

### import notes
from a hangout between peter and Lasse on 29-3-16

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
* better to be strict on ufo format and loosen up later
* there can be log for each import, saying per glyph what went wrong

per glyph:

* wrong starting point, will initially display correct, needs to be fixed beforehand
  * detect: is skeleton line within the black?
    * if not: show skeleton line to user, they decided OK, or repair (externally)
* when pen stroke fails, do it as contour
  * users need to know why pen stroke afield
* no of points < 4 (i.e. 2)
  * can be made to work, but not now
* points made in pairs based on their numbering (1, N; 2, N-1; …)