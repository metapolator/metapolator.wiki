_This is an interaction design research page maintained by Peter Sikking, **m+mi works**, Berlin_

This page is a curated collection of all the _notes of interest_ posts by Peter Sikking, as posted the Metapolator G+ community. These posts are actually research summaries and analysis for the project.

The page is reverse-chronologic and curated—the latter meaning that when insight improves, old cruft is up-cycled or weeded out. This page could also be known as—

## the _read this every three months_ page
_(certainly Peter should… and do some gardening every time.)_
 
### talking to Sonja Stange, hinting ninja at typetogether (truetype hinting, mainly)
_25 Jul 2015_

- got explained the system of hinting for all sizes (assigning extreme nodes to H/V stem groups) and for specific sizes (move points, also the curvature-defining points)
- in fontlab, “it is still 1995” in workflow
- takes a ~day for a single font (sometimes half that), each font in a family individually from scratch
- would kill for interpolation of hinting
- the goal is equal stems and even vertical metrics, as seen for different display sizes (in a waterfall)
- Sonja does not like to touch the curvature-defining points, does it all with position points (this may be personal, we’ll see)
- postscript hinting is much more global (less power but much faster to get done)
- displays are going retina and this may reduce the need for hinting, but a lot more lo-res screens are popping up everywhere (think: internet of things)

### postcards from granshan, Reading
_23 Jul 2015_

Gerard Unger, _Letterforms from the edge of Europe, 700–1200_
 - designing a font to be ‘together’ (fully harmonised) is not the only way; there is also the opposite end of aiming for the eclectic _(ps: but without chaos, so still together)_

Vaibhav Singh, _Pictures of things: context in the time of global design_
- “letters outside their textual context mean nothing.” _(ps: well there is glyphs as material used by graphic designers)_
- “development of typefaces always had a strong political idea behind it.” _(in the context of development of type design in india)﻿_

Jo de Baerdemaeker, _Sherpa: the writing systems of the Himalayas_
- this script was never printed in woodblock or metal
- “each artist has the freedom to express themselves within the different styles” (in the contest of hand-made prayer wheels in Nepal/Bhutan)﻿

Ben Mitchell, _What can Thai teach us about Latinisation?_
- more structural variation (i.e. skeleton) across fonts in thai then in latin
- remember, the loops in thai (loop style) are not serifs﻿

Titus Nemeth, _Harmonised type design revisited_
- the harmonisation of different scripts (for mixed use) does not necessarily mean that these scripts are designed with very similar strokes (i.e. stroke geometry &  parameters)
- the latin fit-in-an-em-square approach does not work well for all scripts in the world
- harmonising is not about making other scripts be ‘like latin’﻿

Susanne Zippel, _The art of multilingual layouting_
- no spaces in scripts like chinese, japanese, korean (so watch out how our specimens works for them)

Thomas Phinney, _New Writing Systems: Amma & Adlam_
- a script with 3 ascender lines, 2 cap heights, 2 baselines, 3 descender lines﻿
 
### digging through the GX [fvar table](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6fvar.html) and [gvar table](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6gvar.html) documentation
_2 Jul 2015_

- they are interpolating on-curve truetype point coordinate deltas (as specified for the extremes of the axes, optimal for an in-between coord);
- truetype curves are defined by on-curve points (~ bezier points) and off-curve points (~ bezier curve handles). these are all points and all of them get moved around by the deltas in the GX gvar table.
- 4 default variation axes (width, weight, slant, optical sizes); ‘Other tags may be defined, but should be registered with Apple DTS (Developer Technical Support).’ it means that you dont know how unregistered tags may be exposed in system UIs, and the same unregistered tag in 2 fonts may do different things.
- spacing and vertical metrics also can receive deltas;
- named instances (== coords on the defined axes) can be part of a DX font;
- the axes, with its ‘Normal’ in the origin work like our crossing master sequences—with (apart from the Normal) 2 or 3 masters per axis;
- this is a small sub-set of our already specified metapolation variant.
 
### an LGM workshop _(more a mutual interview)_ with Loraine Furter about specimens
_5 May 2015_

- specimens are evaluation tools for type designers and promotion material for fonts. that creates dissimilar and overlapping needs (e.g. the promotion material is still evaluated for good-font qualities by typographers);
- in specimens certain words/phrases are used (e.g. ‘Technics SL-1200’) that are related to the vibe of the font; this is used both by the designer of the font and in promotional material;
- Loraine’s main point: the text in the specimen can be also the story of this font; we can do some nice things there from our data, for instance showing the linage (“font Aap was derived from Noot, which was from Mies, which was from Teun.”, or summarise (in BIG lines) the parameter settings that make this master, or the mix that makes this instance (and let’s keep thinking beyond the technical).﻿

### evaluating an early Metapolator prototype, and the one from spring this year
_18 Jul 2014_

* very much a personal prototype, nobody but the creator can work with it.
* surprisingly how working is still with a single-glyph view; in general limited evaluation options.
* fly by numbers: feels quite a bit like forms filling, and then seeing what comes out of that; little can be done hands-on.
* the pain of working glyph-by-glyph is still in the work with the skeletons.
* 4-master metapolation using 2 sliders; of limited Utility.
 
### evaluating Fontlab (fl) and Glyphs (gs) with Dan Reynolds and Rob Keller
_3 Jul 2014_

- in general, it really hurts to watch this glyph-by-glyph approach
- in fl the separation of the glyph editing, metrics setting and evaluating in context is stark; putting these together in gs fells like a big step forward—we can take this further
- in both apps working with curves is finicky (small handles)
- functionality reminder: that a glyph is defined does not mean it should be exported as a result
- the whole topic of how font designers annotate the state of development of glyphs of a font (finished/needs work) is solved primitively with color coding
- gs sets an example for naturally handling a list of instances (not to just copy, but to live up to)
- warning: glyph order is not a trivial issue (urgh)
- working with outlines with handles on top of outlines with handles can quickly become a unwieldy mess﻿
- None work at paragraph level so you need to systematically export your fonts and install them to test them in paragraphs.
 
### a conversation with Joancarles Casasín, Octavio Pardo and Jordi Embodas in Valencia
_22 Jun 2014_

- there is certainly a lot of enthusiasm for radically cutting short the boring work of font making and shrinking the timescales by an order of magnitude.
- there is both fear and wide-eyed optimism about how Metapolator could disrupt the type design world. commoditisation; a flood wave of mediocre fonts? or will design skills be so much more effectively deployed and the type design role expand into custom work?
_(I compared it to the desktop publishing revolution, or the one in digital illustration: there is a lot of crap, but also constant work for top designers and illustrators)_
- within the context of critique of certain ‘hollow’ type design of today: ‘they are putting a slight twist to these same-old fonts. they just want to add their own unique serifs.’
_(something that worries me since a while: the endless, subtle variations that can be conceived for serifs)_
- ‘fonts are just tools, you have to see them in use.’ we talked about the earliest stages of font design and even when there are just 5 characters drawn it has to be evaluated in specimens that are right for the font purpose (e.g. display or body text).
- when aiming to get rid of the boring work: do not forget setting the metadata for fonts and families.﻿

### a conversation with Octavio Pardo in Valencia
_21 Jun 2014_

- ‘being able to control the small details is going to determine whether this is for pros or not.’
- laborious/repetitive tasks are a real drag, to the point of forgoing them (good enough for rock & roll) or doing them one-pass at the end of the project (e.g. kerning).
- **killer quote:** ‘when you start taking control over the interpolation, you run the risk of losing control over the design.’ _(meant is inserting more control points (i.e. masters) in the interpolation to make it ‘curved.’ these control points are then a further burden on big changes.)_
- ‘it would be a dream solution when a control point in a interpolation would be largely defined by interpolation, with some deltas on top.’

### Hofstadter’s _metafont, metamathemathics and metaphysics_
_26 May 2014_

- it is exactly when the fonts get less conventional that the doubt sets in: can this also be done with a (Knuth-type) parameter system;
- he latches exactly on to the one time that Knuth hints at metapolation…
- …and goes on the argue that it cannot be by pointing out the incompatibility of different fonts.

### the first Metapolator Berlin meet
_25 Apr 2014_

- if this is not clear yet: we have to think carefully about the different ways that users can set up a font (trace scans, existing font import, draw from scratch)
- specimens: on paper maybe even more important than on screen. we need to be able to print N variants (along the meta scale(s)) labelled up, at the push of a button, then iterate
- fonts for web: proof within metapolator or out in the browser?
- collaboration: work with two on the same font
- how to get beyond the latin bias in font making (do not hackishly use x-height when there is none); plugins for each script model to steer the metrics?
- it is coming: fonts where script models are mixed
- we observed how much a script model is related to a certain writing instrument used in a certain century; the spine in Metapolator matches the central vector of the hand on the instrument, the stroke around the spine—force, angle, speed
- concern: font designers do not like to load their work into the cloud
- clear: we have to support the two ways masters work: free (by feeling) and precise (measured approach)
- numbers (of parameters) do matter to font designers, the need behind it is repeatability
- some font designers are used to mix tools for different stages in the font-making workflow (exchange via ufo)
- install pain: needed: one-click (or one-URL) install, not this linux package and build hell