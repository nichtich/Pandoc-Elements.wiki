NAME
====

Pandoc::Filter::Multifilter - apply filters from metadata field `multifilter`

DESCRIPTION
===========

This filter is provided as system-wide executable [multifilter](https://metacpan.org/pod/multifilter), see there for additional documentation.

METHODS
=======

new
---

Create a new multifilter.

apply( $doc \[, $format \[, $metadata \] \] )
---------------------------------------------

Apply all filters specified in document metadata field `metafilters`.

FUNCTIONS
=========

find\_filter( $name \[, $DATA\_DIR \] )
---------------------------------------

Find a filter by its name an an optional Pandoc `$DATA_DIR` (`~/.pandoc` by default). Returns a list of command line arguments to execute the filter or throw an exception.

apply\_filter( $doc, $format, @filter )
---------------------------------------

Apply a filter, given by its command line arguments, to a Pandoc [Pandoc::Elements](Pandoc-Elements#Document "wikilink") element and return a transformed Document or throw an exception on error. Can be called like this:

      apply_filter( $doc, $format, find_filter( $name ) );
