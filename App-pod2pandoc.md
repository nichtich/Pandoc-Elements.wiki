NAME
====

App::pod2pandoc - implements pod2pandoc command line script

SYNOPSIS
========

      use App::pod2pandoc;

      # pod2pandoc command line script
      my ($input, $opt, @args) = parse_arguments(@ARGV); 
      pod2pandoc($input, $opt, @args);

      # parse a Perl/Pod file and print its JSON serialization
      pod2pandoc( ['example.pl'], {} );

      # parse a Perl/Pod file and convert to HTML with a template
      pod2pandoc( ['example.pl'], {}, '--template', 'template.html' );

      # process directory of Perl modules
      pod2pandoc( [ lib => 'doc'], { ext => 'html' }, '--standalone' );

DESCRIPTION
===========

This module implements the command line script [pod2pandoc](https://metacpan.org/pod/pod2pandoc).

FUNCTIONS
=========

pod2pandoc( \\@input, \[ \\%options, \] \\@arguments )
------------------------------------------------------

Processed input files with given options (`data-sections`, `podurl`, `ext`, `wiki`, `update`, and `quiet`, see script [pod2pandoc](https://metacpan.org/pod/pod2pandoc) for documentation) . Additional arguments are passed to `pandoc` executable via module [Pandoc](https://metacpan.org/pod/Pandoc).

Input can be either files and/or module names or directories to recursively search for `.pm` and `.pod` files. If no input is specified, Pod is read from STDIN. When processing directories, the last input directory is used as output directory.

This function is exported by default.

parse\_arguments( @argv )
-------------------------

Parses options and input arguments from given command line arguments. May terminate the program with message, for instance with argument `--help`.

SEE ALSO
========

This module is based on [Pod::Simple::Pandoc](Pod-Simple-Pandoc "wikilink"), [Pod::Simple::Pandoc::Modules](Pod-Simple-Pandoc-Modules "wikilink") that use [Pandoc::Element](https://metacpan.org/pod/Pandoc::Element) und [Pandoc](https://metacpan.org/pod/Pandoc).

See [Pod::Simple::HTMLBatch](https://metacpan.org/pod/Pod::Simple::HTMLBatch), [Pod::ProjectDocs](https://metacpan.org/pod/Pod::ProjectDocs), [Pod::POM::Web](https://metacpan.org/pod/Pod::POM::Web), and [Pod::HtmlTree](https://metacpan.org/pod/Pod::HtmlTree) for other modules for batch conversion of Perl documentation.
