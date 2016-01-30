### Compared to text-based languages

<table>
<tr><th>Skov</th><th>The average text-based language</th></tr>
<tr><td>the number of inputs and outputs of every function is visible all the time</td><td>you have to know how many arguments a fonction takes or look it up in the documentation</td></td>
<tr><td>the name of an input or output is displayed when the cursor is over it</td><td>you have to know what arguments a fonction takes (and in which order) or look it up in the documentation</td></td>
<tr><td>it is perfectly natural for functions to have several outputs</td><td>functions only return one value, which can be a tuple that you have to unpack into separate variables</td></td>
<tr><td>you rarely need variables</td><td>you need variables all the time</td></td>
<tr><td>using a value in several places is as natural as drawing two wires</td><td>you have to create an intermediate variable and find a good name for it</td></td>
<tr><td>manipulating sequences is done with higher-order functions (map, filter, reduce)</td><td>manipulating sequences is mostly done with loops (for, while), using variables to iterate, and basically reinventing sequence processing every time</td></td>
<tr><td>the structure of the program is obvious</td><td>the structure of the program is hidden under syntax</td></td>
<tr><td>syntax errors are impossible</td><td>syntax errors are very common</td></td>
<tr><td>giving too many arguments to a function is impossible</td><td>giving too many arguments to a function is a relatively common mistake</td></td>
<tr><td></td><td></td></td>
<tr><td></td><td></td></td>
</table>


### Compared to other visual languages

<table>
<tr><th>Skov</th><th>The average visual language</th></tr>
<tr><td>the graph is rendered automatically</td><td>the user must place nodes manually, spending more time doing interior decoration than programming</td></td>
<tr><td>functional, general-purpose</td><td>most other visual systems seem to be either imperative block-based languages or domain-specific systems</td></td>
</table>

### Other advantages
- small, self-contained system
- no installation process required
- batteries included: there are vocabularies for most common tasks