Welcome to the ketu-prototype wiki!

todo list:
* a tool for function source merging operation
  - ex. [`a=>a.split()`,`b=>b.join()`] → `a=>a.split().join()`
  - (and function composition?)
    - maybe another pipeline is needed
* special function source inputs
  - param setter
  - array slicer
  - output renderer
* autosaving draft functions
  - into localStorage?
* “subpipes” (registered/used as global variables)
  - `const sp = app.subpipes`?

issues:
* crashes during loading some types of json/text data
  - (iPhone 8 Safari)
  - ex. `youjogo.json`,`toadua_dump.json`
  - possibly because of too many lines?
    - (crashes when the data are thrown into the initInput textarea)
    - threshold: approx. 10000 lines?
