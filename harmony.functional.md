# `analysis.harmony.functional`
##  Discussion of features and implementation

This is a discussion of the features initially available in the `analysis.harmony.functional` module ([Open as PDF](images/functional.pdf)).

![preview](images/functional.png)

Questions/suggestions:

* Row 1: 
    * Is it necessary to provide support for "triple" functions like "DDD" or "SSS"?
    * ~~The spacing of double functions will be configurable, also to accomodate differing font faces/weights~~ (https://github.com/openlilylib/analysis/commit/287632cd73a164e4de99fb4804c54bf1a0ff8c1b)
* Row 3: 
    * The strikethrough should be made configurable
    * functions not actually appearing (like intermediate dominants which aren't resolved or chords that can only be related to something that doesn't happen) can currently be visualized by square brackets or by (grey) coloring.
        * Should there be *other* forms of parenthesizing (e.g. curly braces `{}` or angled brackets `<>`?
        * Should it be possible to move such a "phantom" function to a (smaller?) subscript position?
    * v, N, and n are currently hardcoded. Should it be possible to place arbitrary text there?
* Row 4:
    * Currently there is support for three layers of numbers. Is that sufficient?
    * Will "functional" people want to have sharps and flats instead of < and >? If so do we need the optionally before/after the number?
    * Entries centered above/below the function can currently hold numbers only. Should it be possible to write arbitrary text there?
    * Is it necessary to support more than one layer above/below the function?
    * If so, should there be something like a separating line?

*General feature requests:*

* Bracketed/parenthesized functions should be able to print a forward arrow indicating
* Support for "Orgelpunkt" notation
    * as something below a horizontal/diagonal line below the function
    * as something continuing over more than one entry
* Support for `4-3` resolutions
    * as rhythmic events (difficult?)
    * as something printed immediately
