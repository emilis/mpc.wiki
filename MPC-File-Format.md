_Working draft **1.1**._

## Preface

MPC file format is a format for bundling source code in different programming languages into one file. The syntax is optimized for reading and writing by humans.

Recomendations for the _requirements_ and _exports_ parts are added to simplify extracting dependency information and compiling multi-part components into modules in the target language.

#### Example MPC file

    --- partA ---
    
    partContent
    partContent

    --- partB ---------------

    partContent
    partContent

## Structure

An MPC file is a [UTF-8][utf8] text file without [byte order marks][bom].

The file is made from _parts_. Each _part_ is made from its _header_ and _content_.

A **part header** is made from:

1. an empty first line
2. second line consisting of:
    1. 3 minus characters
    1. a space character
    1. part name without spaces or special characters
    1. a space character
    1. 3 or more minus characters
3. an empty third line

The first empty line **must be omitted** at the beginning of a file.

Thus an MPC file must begin with a byte sequence `2d 2d 2d 20` followed by a letter.

**Part content** may be in any format as long as it does not contain _part headers_.

It is up to the human writer of an MPC file to ensure this requirement.

## Recommendations

### Requirements part

It is recommended that multi-part components expose their interdependencies in a _part_ named `requirements`.

#### Example Requirements part
    --- requirements ---
    
    componentB
    directoryC/componentD
    
    ../directoryE/componentF
    /full/path/to/componentG
    importNameForH: componentH

This part will consist of lines. Each line can be one of:

* an empty line (these will be ignored),
* a line containing a _component URL_ (except _finder_ URLs – see below),
* a line containing
    1. _import name_ for the component,
    1. followed by a column character `:`,
    1. and followed by the _component URL_ relative to the file that is being parsed.

#### Component URL

A _component URL_ can be one of:

* an absolute filesystem path without an extension (e.g. `/path/to/component`),
* a relative filesystem path without an extension (e.g. `./sibling`, `../uncle`),
* a filesystem path in the _includePath_ without an extension (e.g. `path/to/component`),
* a schemaless URL (e.g. `//example.org/path/to/component )
* a _finder_ URL consisting of:
    1. a _finder name_ (e.g. `npm`, `github`, `bower`)
    1. followed by a column character `:`,
    1. and followed by a string identifying the component which is passed to the relevant finder.
    
    (e.g. `bower:jquery`).

### Exports part

It is recommended that multi-part components expose their API via a _part_ named `exports`.

#### Example Exports part

    --- exports ---
    
    exportA
    exportB: internalNameForExportB
    
    exportC: createC( withParameter )

This part will consist of lines. Each line can be one of:

* an empty line (these will be ignored),
* a line containing _export name_ if it is the same as the _internal name_ for the exported value,
* a line containing _export name_ followed by a column character `:`, followed by an _internal name_ for the exported value
* a line containing _export name_ followed by a column character `:`, followed by a one-line snippet of code that produces the exported value

### Whitespace in Requirements and Exports

Whitespace characters will be ignored at:

* the beginning of line
* the end of line
* before the first column character
* after the first column character

_For a possible parser implementation [see this](https://github.com/emilis/mpc/blob/39e6fa6f64ca5cfb43689ff5054aec18d03e9a38/modularity.js#L90)._

## Further considerations

The current requirement for the allowed characters in _part names_ is vague. This is intentionally so, until a format is found to describe both the purpose and the syntax of a _part content_. Whatever you use, you should definately avoid spaces, periods `.`, slashes `/` and backslashes `\` in part names.

MPC file format is not intended to be used as a packaging/archiving format. Whatever problems may arise in trying to generate MPC files automaticly will be overriden by the goals of human readability and ease of writing in the further development of this format.

Recommendation for specifying requirements that should be fetched over the network will be added in the near future. If you have expertise to share, please send me your suggestions.

I am sorry for any errors or ambiguities in this document and warmly welcome your feedback.

## Contributing

You can edit this document on GitHub.

Please send your feedback to Emilis Dambauskas <emilis.d@gmail.com>.

[utf8]:      https://en.wikipedia.org/wiki/UTF-8
[bom]:       https://en.wikipedia.org/wiki/Byte_order_mark
