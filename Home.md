# Ideas

On this page, I'll collect random ideas that need further fleshing out before creating an issue for their implementation.

## I18n

While I probably won't write any documentation in any other language than English, I would like to understand, how Sphinx internationalization works. It would be good, if I could provide translations for all my theme's strings. The read the docs theme is the only one I've seen that comes with translated strings.

## Search

I feel like search is the last barrier to understanding and exerting control over Sphinx. I just don't get, how this is wired up. 

## Feedback and Analytics

I need to at least provide support for analytics. 

## Docbook Builder and XML toolchain, other alternatives

I want to build an XML version that can be used with existing XML toolchains. This would offer an easier route to PDFs than depending on LaTeX. What about alternative parsers? It would be nice to support Markdown (not the commonmark thing though) and Asciidoc.

## Testing

It's clear that I need more testing. Both on the code level, as well as on the visual level. The demo pages need to be set up and structured better to reflect all cases I want to support.

## Code Blocks

The only remaining thing now is overflow behavior with highlighted lines. The width is restricted to the width of the highlight div, which has `overflow-x: auto`, so it scrolls horizontally if lines are too long. If a highlighted line overflows, I think it's fine, but if an unhighlighted line overflows, the highlighted line only extends to the width of the div and doesn't overflow. I don't know how to handle this. 
