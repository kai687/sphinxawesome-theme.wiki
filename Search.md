Search is probably the last piece of the puzzle when it comes to Sphinx. It is a weird mix of Python and JavaScript and I just don't understand any part of it at all how it fits together.

I would like to explore three strategies:

## Algolia Search

Really popular with open-source documentation projects, I haven't seen a Sphinx project using it. Would be nice to offer it as a configurable option.

## Elasticsearch

In case, someone wants to roll their own search engine in the enterprise, or doesn't want to depend on Algolia, something like Elasticsearch would be an interesting technology for me to learn.

## Lunr.js

This is probably the better way to go for client-side search. If I understand, how to build the index with Sphinx, I can hook it up to `lunr.js` and I can get rid of all the JavaScript cruft from Sphinx. 