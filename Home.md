# Ideas

On this page, I'll collect random ideas that need further fleshing out before creating an issue for their implementation.

## I18n

While I probably won't write any documentation in any other language than English, I would like to understand, how Sphinx internationalization works. It would be good, if I could provide translations for all my theme's strings. The read the docs theme is the only one I've seen that comes with translated strings.

## Code Blocks

It would be nice to be able to integrate the `samp` directive into the code block. Currently, the `samp` directive gets treated the same as `parsed-literal` blocks, because it isn't only plain text, it contains the markup. 

This could be implemented as another option to the `code-block` directive, e.g., `:placeholder: <placeholder>` which would mark all occurrences of the string `placeholder` in this current code block.

I'm thinking of implementing this as a filter for pygments. Then, it can be combined with all sorts of lexers.