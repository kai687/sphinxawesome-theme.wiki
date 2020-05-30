# Status and Ideas

On this page, I'll collect random ideas that needs further fleshing out. Some of these things may be implemented in a future version of the theme. Hopefully, I'll remember to delete them from this list.

## API docs

This theme ought to have styles for auto-generated API docs. I don't have a project like this right now, therefore I need to find a small one that I can clone and test.

## I18n

While I probably won't write any documentation in any other language than English, I would like to understand, how Sphinx internationalization works. It would be good, if I could provide translations for all my theme's strings. The read the docs theme is the only one I've seen that comes with translated strings.

## Search

Autocomplete instant search. The Typo3 docs have something like that. It must be configurable, so that users can disable it for large indices.

## Performance

For a simple site, I think performance is pretty bad. Since this is a broad topic, I've created a separate page for [Performance](https://github.com/kai687/sphinxawesome-theme/wiki/Performance).

## Feedback and Analytics

Netlify has form support. It would be nice to try out the idea of some sort of feedback mechanism. Also, hook this up to GoogleAnalytics.

## LaTeX

It would be nice to add a 'style' for LaTeX as well. If I also enable this theme as an extension, it could register an extra style for the LaTeX builder. 

## Testing

If I include more configurability to support standard Sphinx behavior, I'd like to think about testing to make sure everything appears as it should be. I don't know if there is a point in using Sphinx's unit tests, or if I want to checkout something like Cypress.

## Documentation

It would be sort of nice to get the available configuration options and their default settings programmatically from the ``theme.conf`` file.