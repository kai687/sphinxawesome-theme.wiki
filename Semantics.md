# Some notes about semantics

The point of using reStructuredText is its expressiveness. I don't have to use backticks for everything and can use roles to express what I want and transform it into the “correct” HTML5 elements. As the downside it puts the burden on the writer to remember all the semantic rules (when to use which role/directive). If in the end, everything is rendered in monospace font, what's the point of all these semantics? 

I found all this on the Mozilla Developer network that quotes the HTML specifications.

## User input (the keyboard input element)

_The `<kbd>` element represents a span of inline text denoting textual user input from a keyboard, voice input, or any other text entry device._ [MDN docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/kbd)
[HTML living standard](https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-kbd-element)

### Examples

- input commands

```html
<p>Use the command <kbd>help mycommand</kbd> to view documentation
for the command "mycommand".</p>
```

- representing keystrokes

```html
<p>You can also create a new document using the keyboard shortcut
<kbd><kbd>Ctrl</kbd>+<kbd>N</kbd></kbd>.</p>
```

They also mention, that wrapping it isn't strictly necessary. One could also do:

```html
<p>You can also create a new document using the keyboard shortcut
<kbd class="key">Ctrl</kbd>+<kbd class="key">N</kbd>.</p>
```
both are easy to style. I am not sure which I prefer. The first one maybe. 

- echoed user input inside program output:

```html
<p>If a syntax error occurs, the tool will output the initial
command you typed for your review:</p>
<blockquote>
  <samp><kbd>custom-git ad my-new-file.cpp</kbd></samp>
</blockquote>
```
(note the use of the `blockquote` element here)

- representing on screen input options:

```html
<p>To create a new file, choose the menu option
<kbd><kbd><samp>File</samp></kbd>⇒<kbd><samp>New
Document</samp></kbd></kbd>.</p>

<p>Don't forget to click the <kbd><samp>OK</samp></kbd> button
to confirm once you've entered the name of the new file.</p>
```

## Program output (the sample element)

_The HTML Sample Element (`<samp>`) is used to enclose inline text which represents sample (or quoted) output from a computer program._
[MDN docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/samp)

### Examples

- program output

```html
<p>When the process is complete, the utility will output the text
<samp>Scan complete. Found <em>N</em> results.</samp> You can then
proceed to the next step.</p>
```

- program output including user input

```html
<pre>
<samp><span class="prompt">mike@interwebz:~$</span> <kbd>md5 -s "Hello world"</kbd>
MD5 ("Hello world") = 3e25960a79dbc69b674cd4ec67a72c62

<span class="prompt">mike@interwebz:~$</span> <span class="cursor">█</span></samp></pre>
```

## Code 

_To represent multiple lines of code, wrap the `<code>` element within a `<pre>` element. The `<code>` element by itself only represents a single phrase of code or line of code._ [MDN docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/code)

according to that, each line of code should be wrapped in a `<code>` tag and all lines should be wrapped inside a `<pre>` tag unless a line of code doesn't make a complete statement. That seems to put an unacceptable burden on the writer. Also, if a `<pre>` tag marks up an element that is to be printed as is, further destructuring seems contradictory.

This is also not mentioned in the [HTML Living standard](https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-code-element)