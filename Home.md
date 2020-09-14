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

## Even better code highlighting

For code blocks, I want to have something like `:lines-added:` and `:lines-removed:` options that would work exactly like the `:emphasize-lines:` option of the current directive. Implementing this will be a pain, as pygments itself does not support it. It is unlikely, I will venture out to do this, but I would need to overwrite the `code-block` directive in order to parse these additional options (this could just be a stub for now). Then, I would probably have to either change the `class PygmentsBridge.highlight_block` implementation (it looks like I can just pass through the `highlight_args` dictionary). But then, I would need to overwrite something in pygments itself to modify the handling. 

This amounts to the same nightmare as if I were to change the HTML structure while building, where I would have to change both Sphinx, and Docutils. I hate this.