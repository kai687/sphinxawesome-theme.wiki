# Performance considerations

As I'm learning more about website performance, I'd like to keep track how to make the best use of performance.
It's unlikely I can achieve what I want with Sphinx alone. 

Ideally, each page would only load the assets it needs. The JavaScript functionality is mostly global, except the code copy button. If there is no code block on that page, we can skip loading the javascript for that page. One rather large improvement would be the removal of the jQuery dependency. It's scheduled for next year's Sphinx 4.0 so maybe I'm not touching this. 

CSS and fonts have the greatest potential here. Every page likely only has 2-3 different text styles (regular, medium for sure. Maybe monospaced if code is there). Likewise for CSS classes.

We need to have a way to apply something like PurgeCSS or related techniques to go through each individual HTML, and strip out all unused CSS from the global CSS file and create a per-page CSS file that can even be inlined. 