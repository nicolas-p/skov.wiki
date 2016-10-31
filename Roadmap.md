### User interface
- scroll vocabulary list when the selected word is not visible
- allow drawing a rectangle around code to factor it automatically

### Programming
- add the possibility of defining initial values for tuple slots
- add the possibility of defining class methods (multimethods if possible)
- _make variadic words more general (`array`, `if`)_
- find a more reliable way of identifying quoted inputs than looking for the "quot" string
- _when the user removes a tuple class, it should be removed completely_
- _find a new implementation for `if`, `while` and `until`_
- add destructors for all already existing tuple classes

### Documentation
- adapt Factor's documentation to Skov
- split stack effects into inputs and outputs

### Bugs
- vocab-gadgets are not always displayed with the correct margin

### Problems with particular words
- `times` : how to write `1/2 10 [ sq ] times .` ?

### Other
- _automatically execute words imported from files_

### Non-Mac platforms
- ship the *Linux Biolinum* font with Skov and use it in the interface without installing it on the system
