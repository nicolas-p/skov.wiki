### User interface
- add scrolling to definition area
- make Retina images
- make graph rendering faster
- add dialog to choose between words that have the same name
- add preference window to select interactive vocabularies
- add a completion popup when the user presses TAB
- make connectors bigger when they are under the cursor
- replace slot nodes with a table

### Programming
- add the possibility of defining initial values for tuple slots
- add the possibility of defining class methods
- add a variadic word to replace `1array`, `2array`, `3array` and `4array`
- find a more reliable way of identifying quoted inputs than looking for the "quot" string

### Documentation
- adapt Factor's documentation to Skov
- remove method listings from browser

### Non-Mac platforms
- ship the *Linux Biolinum* font with Skov and use it in the interface without installing it on the system

### Bugs
- vocab-gadgets are not always displayed with the correct margin
- incomplete graphs do not always display an error icon

### Problems with particular words
- `times` : how to write `1/2 10 [ sq ] times .` ?

### Other
- write Skov version in exported files