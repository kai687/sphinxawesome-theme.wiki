This is technically a completely separate project without any
connections to building a website, which is what this project
is about. If I make any attempt at this, this will be a completely
separate extension.

I would like to be able to produce PDFs without relying on LaTeX.
A proven alternative, albeit equally old-fashioned,
would be to convert the ReST document into Docbook XML,
then use XSLT to create XML-FO intermediate output,
then using Apache FOP to create PDFs from that.
I could validate at each step to make sure the parsing is robust
(impossible to do with LaTeX) and 
I would not have to choose between an old LaTeX distribution
on Linux images or a new TeXLive distribution where there is no concept
of package, version, or dependency management.

It could really be any XML if I think about it. Theoretically,
I could just use the built-in XML builder and write my XSL transformations
on top of that. Docbook is just so much more widely supported
that I think, this offers greater flexibility.