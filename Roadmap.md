### User interface
- improve scrolling in vocabulary list
- add scrolling to definition area
- improve node colours/appearance
- make graph rendering faster
- add dialog to choose between words that have the same name
- add preference window to select interactive vocabularies
- add a completion popup when the user presses TAB
- ship the *Linux Biolinum* font with Skov and use it in the interface without installing it on the system (already done on Mac)
- make the result button appear immediately when needed
- display unconnected nodes closer to the graph
- when the user presses W with the cursor on a connector, a new word should be added with the connection already made

### Programming
- add limited access to the object system (defining tuple classes with automatic generation of constructors, accessors, mutators and destructors)
- add a variadic word to replace `1array`, `2array`, `3array` and `4array`

### Other technical stuff
- put user code into a different image or at least allow exporting vocabularies to a separate image
- decide what vocabularies should be included in the image
- when a Skov word is deleted, the underlying Factor word should be deleted too

### Documentation
- put documentation on the Web
- adapt Factor's documentation browser to Skov