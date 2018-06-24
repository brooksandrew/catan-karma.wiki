
### Front-ends

* https://github.com/rosshamish/catan-spectator:    
  Could be leveraged for front end and collecting player placement data.  Would be nice to add roll capability.

* https://github.com/johngunderman/catan : 
  Pure flask and JS implementation of catan... if it works would be easier to integrate than `catan-spectator` into our own app (not tkinter).  However it's from 7 years ago and I see ~"this is a hack" smattered throughout some of this code.  Running `python catan/frontend.py` didn't work out of the box for me in a python2 environment.  Looks like a database needs to be instantiated first.

* https://github.com/frankh/catan-game/tree/master/server :  Javascript and Flask containerized in docker... and Python3... all good signs.  Untested.

* https://github.com/seansegal/tincisnotcatan :  
  Heroku app. written in Java and JS.  Works.  Hosted [here](http://tinc.herokuapp.com/board?).  Nice front-end in browser with interativity for building and rolling

* https://github.com/ozthekoder/catan-client, https://github.com/ozthekoder/catan-server
  installed both with `npm install`.  Could not run successfully w `npm start`.

### APIs

* https://github.com/josefwaller/PyCatan
  Python API only


### Papers

* [Real-time Decision Making for Adversarial Environments
Using a Plan-based Heuristic](http://download2.nust.na/pub4/sourceforge/j/js/jsettlers/Dissertation/Version%201.0/Dissertation.pdf):
  * Robert Thomas PhD Thesis, Northwestern
  * Describes hex coordinate system used in hexgrid