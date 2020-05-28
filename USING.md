In SWOOP, an class is defined like:
```
CLASS POINT
   VARIABLE X
   VARIABLE Y
   : DOT ( -- )   X ? Y ? ;
END-CLASS
```
and instances of it can be defined by:
```
POINT BUILDS PT     \ a static entity in the dictionary
POINT NEW ( a)      \ this is a dynamically created entity
  ( a) VALUE MYPT   \ NEW returns an address, we must save it!
```
```PT``` is easy to reference
```
5 PT X !
28 PT Y !
PT DOT
```
But how do we reference ```MYPT``` ?
```
USING POINT   17 MYPT X !
USING POINT    2 MYPT Y !
USING POINT      MYPT DOT
```
A bit clumsy, but watch what we can do with it in a definition!
```
POINT NEW  VALUE PT1
POINT NEW  VALUE PT2
POINT NEW  VALUE PT3

: SET ( x y object -- )
   >R  USING POINT  R@ Y !  USING POINT R@ X !  R> DROP ;
  4 5 PT1 SET
111 2 PT2 SET
  3 4 PT3 SET
```
Of course, we could simply define a method in ```POINT``` to do that, and
use static objects. But with this technique, we can define an arbitrary 
set of objects at run time, store their addresses in an array or linked
list, and continue to use them in a programmatic way. 

The syntax could use a bit of improvement; this helps:
```
: SET ( x y object -- )
   [OBJECTS POINT NAMES PT OBJECTS]    \ kinda like local variables
   PT Y !  PT X ! ;
```
without having to    