js ecosystem has a lot of prewritten libraries  
some are pure js, eg d3.js, some with additional DSLs and types, like React

sjs coders want to leverage that ecosystem (of existing libraries in the js world)  
pure js code is dynamically typed. a library will expose an api.  
eg [a d3js function for random int](https://observablehq.com/@d3/d3-random#int)  
its behaviour is undefined if we change the type of argument to string, eg "badata"

when wanting to leverage these external js apis
into sjs, we can either go down the js.Dynamic path  
> You can read and write any field of a js.Dynamic, as well as call any method with any number of arguments. All input types are assumed to be of type js.Any, and all output types are assumed to be of type js.Dynamic. 

the saner path is to write typed sjs APIs for the untyped js apis  
so that, before anytime those terminal apis are called,  
if we go through the typed facade path,  
we can leverage the static typing in sjs
to avoid a lot of silly mistakes at compile time.

so instead of calling the terminal js apis, we are calling the facades
which ensure that the clients are wiring stuff in the right ways
so far as the client land's wiring/usage of those apis is concerned.

writing facades for upstream js libraries is a lot of work.
but also, a concern common to anyone wishing to use a particular js library

eg, i want to use d3js in my sjs code. 