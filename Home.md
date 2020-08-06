# Status and Ideas

On this page, I'll collect random ideas that needs further fleshing out. Some of these things may be implemented in a future version of the theme. Hopefully, I'll remember to delete them from this list.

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

## Testing

If I include more configurability to support standard Sphinx behavior, I'd like to think about testing to make sure everything appears as it should be. I don't know if there is a point in using Sphinx's unit tests, or if I want to checkout something like Cypress.

## Documentation

It would be sort of nice to get the available configuration options and their default settings programmatically from the ``theme.conf`` file. In order to to that, I need access to the Builder object and call `self.theme.get_options()`. I think that's easiest to get all the theme options. If I hook up the function to an event where the Builder is initialized, that would work. 