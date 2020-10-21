# Ideas

On this page, I'll collect random ideas that need further fleshing out before creating an issue for their implementation.

## I18n

While I probably won't write any documentation in any other language than English, I would like to understand, how Sphinx internationalization works. It would be good, if I could provide translations for all my theme's strings. The read the docs theme is the only one I've seen that comes with translated strings.

## Search

Autocomplete instant search. The Typo3 docs have something like that. It must be configurable, so that users can disable it for large indices.

## Feedback and Analytics

Netlify has form support. It would be nice to try out the idea of some sort of feedback mechanism. Also, hook this up to GoogleAnalytics.

## Docbook Builder and XML toolchain

I want to build an XML version that can be used with existing XML toolchains. This would offer an easier route to PDFs than depending on LaTeX. 

## Testing

If I include more configurability to support standard Sphinx behavior, I'd like to think about testing to make sure everything appears as it should be. I don't know if there is a point in using Sphinx's unit tests, or if I want to checkout something like Cypress.

I think a good start would be a list of things that I expect to work and then manually test this. If I have such a list, I could think about automating the tests. 

## Code Blocks

I've got the code blocks _with_ syntax highlighting down. Parsed literals also work. What about `::`? They are parsed through pygments, because they aren't parsed literals, but aren't highlighted unless `highlight_language` is set. That means, if I set the document-wide `highlight` or the project-wide `highlight-language` option, `::` may as well be a highlighted block. 

The `default` is meant to be similar to `python3` but falls back to `none`. I think, it can be nice, if you only ever use one programming language in your docs, then the `::` is easier to read and write. 

That means, I need to a) wrap those blocks in a container as well and b) have some logic that only displays `code-lang` if it is neither default nor none.