It became evident that the modifications I made to the Sphinx HTML writer are not robust with respect to IDs, permalinks, etc.
This is a part that needs to be more thoroughly tested with and without explicit labels.

- Headings
  * with and without `sphinx.ext.autosectionlabel`

- Tables
- Figures
- Code blocks
- Definitions (autodoc)
- Admonitions
- ???

I'm probably going to re-write the tests so that each directory's test document covers just a tiny fraction, e.g. test the headings with and without extension, with and without explicit label. Then, every test should be done twice. Once with a default Sphinx theme to get the baseline, once with the awesome theme to see the difference. 