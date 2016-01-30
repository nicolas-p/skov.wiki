### Compared to most text-based languages

<table>
<tr><th>Skov</th><th>The average text-based language</th></tr>
<tr><td>the number of inputs and outputs of every function is visible all the time</td><td>you have to know how many arguments a fonction takes or look it up in the documentation</td></td>
<tr><td>the name of an input or output is displayed when the cursor is over it</td><td>you have to know what arguments a fonction takes (and in which order) or look it up in the documentation</td></td>
<tr><td>it is perfectly natural for functions to have several outputs</td><td>functions only return one value, which can be a tuple that you have to unpack into separate variables</td></td>
<tr><td>you rarely need variables</td><td>you need variables all the time</td></td>
<tr><td>using a value in several places is as natural as drawing two wires</td><td>to use a value in several places, you have to create an intermediate variable and find a good name for it</td></td>
<tr><td>manipulating sequences is done with higher-order functions (map, filter, reduce)</td><td>manipulating sequences is mostly done with loops (for, while), using variables to iterate, and basically reinventing sequence processing every time</td></td>
<tr><td>the structure of the program is obvious</td><td>the structure of the program is hidden under syntax</td></td>
<tr><td>syntax errors are impossible</td><td>syntax errors are very common</td></td>
<tr><td>giving too many arguments to a function is impossible</td><td>giving too many arguments to a function is a relatively common mistake</td></td>
<tr><td></td><td></td></td>
<tr><td></td><td></td></td>
</table>

### Compared to Factor
Skov is based on Factor, which is a fantastic system, but has certain drawbacks:
<table>
<tr><th>Skov</th><th>Factor</th></tr>
<tr><td>stack shufflers are completely unneccessary</td><td>stack shufflers are a necessary evil</td></td>
<tr><td>most dataflow combinators are unnecessary</td><td>dataflow combinators are used all the time</td></td>
<tr><td>the structure of the code is displayed explicitly</td><td>the structure of the code is completely lost; it has to be reconstructed by simulating the stack in your head</td></td>
<tr><td>friendly to beginners/newcomers</td><td>newcomers run away screaming (I guess) (and the velociraptor mascot is probably not the main reason)</td></td>
</table>

### Compared to Lisp
<table>
<tr><th>Skov</th><th>Lisp</th></tr>
<tr><td>really no syntax</td><td>no syntax, except for a lot of parentheses</td></td>
<tr><td>the structure of the code is displayed explicitly</td><td>the structure of the code is still hidden under nested parentheses</td></td>
<tr><td>data flow is easy to follow, from top to bottom</td><td>data flow is not so obvious, it is from inside to outside, and often from right to left</td></td>
</table>

### Compared to other visual languages

<table>
<tr><th>Skov</th><th>The average visual language</th></tr>
<tr><td>the graph is rendered automatically</td><td>the user must place nodes manually, spending more time doing interior decoration than programming</td></td>
<tr><td>functional</td><td>a lot of visual systems are imperative block-based languages with few advantages compared to text languages</td></td>
<tr><td>general-purpose</td><td>a lot of visual systems are domain-specific (3D-rendering, simulation, ...)
</table>

### Other advantages
- small, self-contained system
- no installation process required
- batteries included: there are vocabularies for most common tasks
- a child can use it