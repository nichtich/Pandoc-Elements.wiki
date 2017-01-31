NAME
====

Pod::Simple::Pandoc - convert Pod to Pandoc document model

SYNOPSIS
========

      use Pod::Simple::Pandoc;

      my $parser = Pod::Simple::Pandoc->new;
      my $doc    = $parser->parse_file( $filename );

      # result is a Pandoc::Document object
      my $json = $doc->to_json;
      my $markdown = $doc->to_pandoc( -t => 'markdown' );
      $doc->to_pandoc(qw( -o doc.html --standalone ));

DESCRIPTION
===========

This module converts POD format documentation ([perlpod](https://metacpan.org/pod/perlpod)) to the document model used by [Pandoc](http://pandoc.org/). The result object can be accessed with methods of [Pandoc::Elements](Pandoc-Elements "wikilink") and emitted as JSON for further processing to other document formats (HTML, Markdown, LaTeX, PDF, EPUB, docx, ODT, man…).

The command line script [pod2pandoc](https://metacpan.org/pod/pod2pandoc) makes use of this module, for instance to directly convert to PDF:

      pod2pandoc input.pod -o output.pdf

OPTIONS
=======

data-sections  
Parse [data sections](#data-sections) of pandoc input formats with [Pandoc](https://metacpan.org/pod/Pandoc) and merge them into the document (disabled by default).

podurl  
Base URL to link Perl module names to. Set to <https://metacpan.org/pod/> by default.

METHODS
=======

parse\_file( $filename | \*INPUT )
----------------------------------

Reads Pod from file or filehandle and convert it to a [Pandoc::Document](https://metacpan.org/pod/Pandoc::Document). The filename is put into document metadata field `file` and the module name. The NAME section, if given, is additionally split into metadata fields `title` and `subtitle`.

parse\_and\_merge( @files\_or\_modules )
----------------------------------------

Reads Pod from files or modules given by name and merges them into one [Pandoc::Document](https://metacpan.org/pod/Pandoc::Document).

parse\_string( $string )
------------------------

Reads Pod from string and convert it to a [Pandoc::Document](https://metacpan.org/pod/Pandoc::Document). Also sets metadata fields `title` and `subtitle`.

parse\_dir( $directory )
------------------------

Recursively looks for `.pm` and `.pod` files in a given directory and parses them. Returns a hash reference with filenames mapped to [Pandoc::Document](https://metacpan.org/pod/Pandoc::Document) objects. Each document is enriched with metadata fields `base` (relative path from each file to the base directory) in addition to `file`, `title`, and `subtitle`.

parse\_modules( \[ $directory \], %options )
--------------------------------------------

Same as method `parse_dir` but returns a [Pod::Simple::Pandoc::Modules](Pod-Simple-Pandoc-Modules "wikilink") instance that maps module names to [Pandoc::Document](https://metacpan.org/pod/Pandoc::Document) instances. The source directory can also be specified with option `source`. Option `quiet` disables warnings for skipped files. See module [Pod::Simple::Pandoc::Modules](Pod-Simple-Pandoc-Modules "wikilink") for further usage.

MAPPING
=======

Pod elements are mapped to Pandoc elements as following:

Formatting codes
----------------

[Formatting codes](https://metacpan.org/pod/perlpod#Formatting Codes) for *italic text* (`I<...>`), **bold text** (`B<...>`), and `code` (`C<...>`) are mapped to Emphasized text (`Emph`), strongly emphasized text (`Strong`), and inline code (`Code`). Formatting code for `filenames` (`F<...>`) are mapped to inline code with class `filename` (`` `...`{.filename} `` in Pandoc Markdown). Formatting codes inside code and filenames (e.g. `code with bold` or `http://example.org/` as filename) are stripped to unformatted code. Character escapes (`E<...>`) and `S<...>` are directly mapped to Unicode characters. The special formatting code `X<...>` is ignored.

Links
-----

Some examples of links of different kinds:

<http://example.org/>

[pod2pandoc](https://metacpan.org/pod/pod2pandoc)

["OPTIONS" in pod2pandoc](https://metacpan.org/pod/pod2pandoc#OPTIONS)

[perl(1)](http://linux.die.net/man/1/perl)

["ENVIRONMENT" in crontab(5)](http://linux.die.net/man/5/crontab)

[hell itself!](http://linux.die.net/man/5/crontab)

Link text can contain formatting codes:

[the `pod2pandoc` script](https://metacpan.org/pod/pod2pandoc)

Internal links are not supported yet:

["MAPPING"](#mapping)

[mapping from PoD to Pandoc](#mapping)

Titles *may contain formatting `codes`*!
----------------------------------------

Lists
-----

1.  Numbered lists are
2.  converted to `NumberedList` and

    -   Bulleted lists are
    -   converted to

        `BulletList`

Definition  

Lists  

are  
*also* supported.

=over/=back
-----------

> An `=over`…`=back` region containing no `=item` is mapped to `BlockQuote`.

Verbatim sections
-----------------

      verbatim sections are mapped
        to code blocks

Data sections
-------------

Data sections with target `html` or `latex` are passed as `RawBlock`. `HTML`, `LaTeX`, `TeX`, and `tex` are recognized as alias.

With option `parse-data-sections` additional targets supported by pandoc as input format (`markdown`, `markdown_github`, `rst`…) are parsed with [Pandoc](https://metacpan.org/pod/Pandoc) and merged into the result document.

<p>
  HTML is passed through

  as <i>you can see here</i>.
</p>


<div>HTML is automatically enclosed in
  <code>&ltdiv>...&lt/div></code> if needed.</div>

\LaTeX\ is passed through as you can see here.

\LaTeX\ sections should start and end so Pandoc can recognize them.

SEE ALSO
========

This module is based on [Pod::Simple](https://metacpan.org/pod/Pod::Simple) ([Pod::Simple::SimpleTree](https://metacpan.org/pod/Pod::Simple::SimpleTree)). It makes obsolete several specialized `Pod::Simple::...` modules such as [Pod::Simple::HTML](https://metacpan.org/pod/Pod::Simple::HTML), [Pod::Simple::XHTML](https://metacpan.org/pod/Pod::Simple::XHTML), [Pod::Simple::LaTeX](https://metacpan.org/pod/Pod::Simple::LaTeX), [Pod::Simple::RTF](https://metacpan.org/pod/Pod::Simple::RTF) [Pod::Simple::Text](https://metacpan.org/pod/Pod::Simple::Text), [Pod::Simple::Wiki](https://metacpan.org/pod/Pod::Simple::Wiki), [Pod::WordML](https://metacpan.org/pod/Pod::WordML), [Pod::Perldoc::ToToc](https://metacpan.org/pod/Pod::Perldoc::ToToc) etc.
