# Status and Ideas

On this page, I'll collect random ideas that need further fleshing out before creating an issue for their implementation.

## Module docs

Some basic styling for module documentation would be nice, although I think `pdoc3` does a much better job at this than any Sphinx-based docs I have seen. I probably need some inspiration from other projects for this, otherwise I'll try to emulate what `pdoc3` does styling wise.

## I18n

While I probably won't write any documentation in any other language than English, I would like to understand, how Sphinx internationalization works. It would be good, if I could provide translations for all my theme's strings. The read the docs theme is the only one I've seen that comes with translated strings.

## Search

Autocomplete instant search. The Typo3 docs have something like that. It must be configurable, so that users can disable it for large indices.

## Feedback and Analytics

Netlify has form support. It would be nice to try out the idea of some sort of feedback mechanism. Also, hook this up to GoogleAnalytics.

## LaTeX

It would be nice to add a 'style' for LaTeX as well. If I also enable this theme as an extension, it could register an extra style for the LaTeX builder. 

I would need the `.sty` file to be a Jinja template to replace things like the current year, project name and manual title.

This is actually going to come soon as a separate extension. The prototype is already done. 

## Docbook Builder and XML toolchain

I want to build an XML version that can be used with existing XML toolchains. This would offer an easier route to PDFs than depending on LaTeX. 

## Testing

If I include more configurability to support standard Sphinx behavior, I'd like to think about testing to make sure everything appears as it should be. I don't know if there is a point in using Sphinx's unit tests, or if I want to checkout something like Cypress.

I think a good start would be a list of things that I expect to work and then manually test this. If I have such a list, I could think about automating the tests. 