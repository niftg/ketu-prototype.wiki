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
* [x] autosaving draft functions
  - [x] into localStorage/sessionStorage
* “subpipes” (registered/used as global variables)
  - `const sp = app.subpipes`?
* single config menu of whole app?
* pause pipeline
* (handle async function pipes?)

issues:
* possibly crashes during loading some types of json/text data
  - (iPhone 8 Safari)
  - [x] ex. `youjogo.json`,`toadua_dump.json`
  - possibly because of too many lines?
    - (crashes when the data are thrown into the initInput textarea)
    - [x] threshold: approx. 10000 lines?
