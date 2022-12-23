## Structure

This applies to the product document structure (Front-Matter YAML for Metadata, and Markdown for the text).

### Front Matter YAML

Order of attributes (each block is separated by a blank line):
1. Product level informations (`title`, `category`, `iconSlug`, `permalink`, `alternate_urls`, `versionCommand`, `releasePolicyLink`, `changelogTemplate`)
2. Formatting (`releaseLabel`, `LTSLabel`, `activeSupportColumn`, `releaseColumn`, `releaseDateColumn`, `eolColumn`)
3. Product identifiers (`identifiers`)
4. Auto update configuration (`auto`)
5. Release cycles (`releases` - each release is separated by a blank line).

Some rules on individual fields:

- Dates (such as `releaseDate`) must never be quoted.
- Versions and cycles must always be quoted (double quotes).
- `changelogTemplate` must be on one line, between double quotes if it's containing a liquid expression.

## Text

Some rules regarding the markdown description:

- Keep Product Description limited to the first blockquote.
- Try to keep line length at 100 characters maximum.
- No [links reference definitions](https://github.github.com/gfm/#link-reference-definitions), except if a link is repeated.
- Explain acronyms if it is not obvious or part of the product name (but try to avoid acronyms).
- Do not use `<abbr>`, use the following syntax `*[<acronym>]: <title>` (put at the end of the file). With this syntax you don't have to repeat the definition multiple times.

# Tone

TODO