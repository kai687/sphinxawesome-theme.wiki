This page collects idea about the bigger picture. Apart from small docs project to host on _Read the docs_ or wherever, documentation pages are embedded into bigger web sites. Then it becomes the question, how to deal with that. 

I want to create my own _home page_ for `sphinxawesome.xyz`. This page will be created in something other than Sphinx. Let's say NextJS for now. I'm thinking of addding more sections to this project, for example, tutorials to note down how I did everything. There's not a lot of resources for advanced Sphinx topics out there. So, I would have:

- `sphinxawesome.xyz`: home page
- `sphinxawesome.xyz/about`: an about this project page, not sure if it's needed
- `sphinxawesome.xyz/tutorials`: this section contains all the tutorials. I should aim for at least 5 for a start, but work out a strategy to deliver at least 10. 
- `sphinxawesome.xyz/docs`: This page should redirect to the two different flavours of this project: 
   - `sphinxawesome.xyz/docs/sphinx`: The current documentation using Sphinx. 
   - `sphinxawesome.xyz/docs/next`: A version of the docs with the same content, but using the JSON builder from Sphinx and then pulling this content into NextJS.