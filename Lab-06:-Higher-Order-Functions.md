Feb 20, 2019 (Lab)
Higher Order Functions

Map: When you want to apply some transformation ot everything in some list

Filter: When you want to get rid of some irrelevant elements in a list

Composition: When you want to apply 1 function after another
***
### Examples for foldr and foldl
```
fun listToString [] = ""
  | listToString (x::xs) = x^listToString(xs)
fun concat [] = []
  | concat (x::xs) = x @ concat xs

We can make a higher order function to abstract both of these!
fun foldr _ z [] = z
  | foldr g z (x::xs) = g(x, foldr g z xs)
val listToString = foldr op(^) ""  
                  (*same as fn xs => folr op^ "" xs *)
val concat = foldr op(@) []

fun prod([], acc) = acc
  | prod(x::xs, acc) = prod(xs, x*acc)
fun rev([], acc) = acc
  |rev(x::xs, acc) = rev(xs, x::acc)

Make a higher order function to abstract accumulation!
fun foldl _ acc [] = acc
  | foldl g acc (x::xs) = foldl g (g(x,acc)) xs
val prod = foldl op* 1
val rev = foldl op:: []
```
***
### Mapping function
```
fun map f [] = []
  | map f (x::xs) = (f x)::(map f xs)

map: ('a -> 'b)->'a list->'b list

Functions are left associative, but the arrows in typing are right associative:
Typing--
int->string->int 
= int->(string->int)
!= (int->string)->int

Function call--
f g x
= (f g) x
!= f (g x)

fun filter p [] = []
  | filter p (x::xs) = 
  if (p x) then x::(filter p xs)
  else (filter p xs)

p: 'a -> bool
L: 'a list
filter: ('a -> bool)-> 'a list -> 'a list
```
***
### Function Composition
```
fun o  (f, g) = (fn x => f(g(x)))
Type of composition: ('b -> 'c) * ('a -> 'b) -> ('a -> 'c)
f: ('b -> 'c)
g: ('a -> 'b)
Thefore, f(g): ('a -> 'c)
```
