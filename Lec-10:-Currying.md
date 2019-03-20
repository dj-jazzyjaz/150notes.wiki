Feb 19, 2019

What does the type int->int->int mean?  
int->(int->int) function that takes an int and returns a int->int function  
```
fun plus (x: int): int -> int =
  fn (y:int) => x + y

plus 3: int -> int
[3/x] fn(y: int) => x + y ~= fn(y: int) => 3 + y

plus 3
=> [3/x] body of plus
=> [3/x] fn(y:int) => x + y

plus 3 4 
=> [3/x](fn y => x + y) 4
=> [3/x][4/y] x+y
=> 7

fun add(x, y) = x + y
```
Look at the types:  
add : int * int -> int  
plus: int-> int -> int  
Notice that we have * vs ->  
plus is the "curried" version of add  
```
fun plus (x: int) (y: int): int = x + y
(syntactic sugar for what we had before)

fun f(x:int)=
  let
    val z:int = 5
  in
    fn(y:int) => x+y+z
  end
f: int->int->int
f3
=> [3/x, 5/z] fn y=>x+y+z
```
***
```
(*filter: ('a->bool) -> 'a list -> 'a list
  REQUIRES: p is total
  ENSURES: filter p L returns all elements of L that satisfy P (preserve order))
*)
fun filter (p: 'a->bool)([]: 'a list): 'a list = []
  | filter p (x::xs) = if p(x) then x::(filter p xs) else (filter p xs)

val keepevens = filter (fn n => n mod 2 = 0) 
```
What is the type of keepevens?  
  keepevens gives filter the argument int->bool, thus instantiating the 'a to int  
  So, keepevens: int list -> int list  
```
keepevens[~1, 0, 3, 2, 4, 7] => [0, 2, 4]
``` 
  same as filter (fn n=>n mod 2 = 0) [7, 2, 8, 9] => [2, 8]  
  But, this doesn't take advantage of curried form  
  With this form, we always need a tuple including both arguments  
  With currying, we can just input the first argument  

```
map: ('a -> 'b) -> 'a list -> 'b list
Idea: we want map f [x1 ... xn] ~= [f(x1) ... f(xn)]
fun map f [] = []
  | map f (x::xs) = (f x)::(map f xs)

map (fn n => 2*n) [1, ~3, 4] => [2, ~6, 8]
```  
  What is the work of map?  
  Given that the function is constant, O(n)  
  Note: if we don't input a list, then it is O(1)  
```
val double = map(fn n => 2*n)
(double: int list->int list)
double [3, 2, 9] => [6, 4, 18]

fun map f =
  let fun mp [] = []
        | mp (x::xs) = (f x):(map xs)
  in
    mp
  end
```
***
```
foldl and foldr: ('a * 'b -> 'b) -> 'b -> 'a list -> 'b
uses an accumlator function

foldr f z [x1, ..., xn] ~= ... f(xn-1, f(xn, z)) ...)
```
z is the base case  
[x1 .. xn] is the list  
f is the function you apply to element of array and base case element  

```
foldr (op +) 0 [1 2 3 4] => 10

foldl (fn(x,y)=>x-y 0 [1, 2, 3, 4]) =>
1-0 = 1
2-1 = 1
3-1 = 2
4-2 = 2
or 4-(3-(2-(1-0))) = 2

foldr (fn(x,y)=>x-y 0 [1, 2, 3, 4]) =>
4-0 = 4
3-4 = -1
2--1= 3
1-3 = -2
or 1-(2-(3-(4-0))) = -2

Work: when function is constant, O(n)

fun foldr f z [] = z
  | foldr f z (x::xs) = 

fun foldl f z [] = z
  | foldl f z (x::xs) = foldl f (f(x, z)) xs
This is tail recursive, since we are calculating the current state and then assuming that past states of caller have already been computed.

Compute max of unary ints in list L
foldl Int.max 0 L
val maaxer - foldl Intmax 0

List.exists: ('a -> bool) -> 'a list -> bool
Listforalll

List.exists p [] ~= false
List.forall p [] ~= true
```
Foldl vs Foldr  
foldl: the leftmost element gets used first and then in every subsequent computation we use the results that involved elements from the left side first  
foldr: we start the computation on the right side and the leftmost element isn’t used until we’ve gone through all the other elements.












