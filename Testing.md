It became evident that the modifications I made to the Sphinx HTML writer are not robust with respect to IDs, permalinks, etc.
This is a part that needs to be more thoroughly tested. Then, I would like to embark on the journey of visual regression testing as well.
Since I can query the DOM all I want, that's fine, but I can't check for any dynamic JavaScript behavior and CSS glitches.

## Unit/Integration testing

This part is being done with `pytest`. I would like to achieve 100% test coverage to make sure all the copied/pasted stuff from Sphinx and docutils still works as intended. My tests also need to be more efficient and better structured. It's easy to loose track. I also think, that I test a couple of things twice, so getting a better structure in place would resolve that. 

Apart from increasing coverage, I don't understand yet, how I can encapsulate the sphinx building into a fixture that all the tests in a module have access to. I don't want to build and parse each test document every single time. The issue I faced when last trying this, was that the `sphinx` marker has scope `function`, where I would need something of scope `module`, so I don't know how to deal with that yet.

## Visual Testing

Cypress should be the way to go, but if there is something python-based, that would be better for this project, I think. I need to research and then test some approaches. 