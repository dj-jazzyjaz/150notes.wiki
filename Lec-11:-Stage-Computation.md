Lecture 11
Feb 21, 2019

## Staged Computation
### Function composition
```
infix o
fun (f o g)(x) = f(g(x))
(op o): ('b->'c)*('a->'b)->'a->'c

val double = fn x => 2*x
val increment = fn x => x+1

double o increment ~= fn x => 2*(x+1)
increment o double ~= fn x => 2*x + 1
```
These functions are equivalent.

***
### Combinators
We can think of function as a 'vector' or 'type' space.  
We can define functions on functions such as ++ and **.  
```
fun (f ++ g)(x) = f (x) + g(x)
fun (fun ** g)(x) = f(x) * g(x)
fun MIN(f, g)(x) = Int.min(f(x), g(x))
fun square(x) = x*x
```
What is the type?  
('a->int)*('a->int) -> 'a->int
You take two functions from 'a->int and return a function from 'a to int  
```
val someQuadratic = square ++ double ** increment
                     x^2        2x       x+1
someQuadratic ~= 3x^2 + 2x

val lower = MIN(square, double)
lower (~2) => ~4
lower 1 => 1
```
***
### Staged Computation
```
fun f(x:int, y:int):int =
  let
    val z:int = horriblecomputation(x)
  in
    z + y
  end
```
What if horriblecomputation took 10 months?  
Three calls would take 30 months!!
```
fun g(x: int)(y: int):int = 
  let 
    val z = horrc(x)
  in
    z+y
  end

val g5 = g 5
```
f: int * int -> int
g: int->int->int
g5: int->int

What if we run  
g5 7  
g5 10  
g5 2  

```
[fn (x:int, y:int) => let val z = hc(x) in z + y end/f]
[fn (x:int) => fn(y:int) => let val z = hc(x) in z + y end/g]
[[5/x] fn (x:int) => fn(y:int) => let val z = hc(x) in z + y end/ g5]
```
Each time we call g5 on an argument, that argument gets bound to y and then we evaluate (including the evaluation of the horrible computation).
Thus, 3 calls to g5 still takes 30 monthes. 
```
(*h: int->int->int *)
fun h (x:int):int->int = 
  let 
    val z:int = hc(x) 
  in
    fn y => y+z
  end
```
Now, we do the horrible computation in the let statement and return a lambda expression with z pre-calculated. The closure is now
```
[fn(x:xt)=>let val z: hc(x) in fun(y:int)=>y+z end / h]
h5 => [5/x] let val z = hc(x) => [5/x, 172819/z] fn(y:int) => y + z 
```
So the binding of h5 is 
```
[[5/x, 172819/z] fn(y:int) => y + z / h5]
```
The computation time is 
```
val h5 = h 5  (10 monthes)
hs 7 (quick)
hs 2 (quick)
hs 5 (quick)
```
This is called **staging**. Put the work where you want it.
***
Maps and filters with trees
```
datatype 'a tree = Empty|Node of 'a tree * 'a * 'a tree
(*map: ('a->'b)-> 'a tree ->'b tree *)
fun map _ Empty = Empty
  | map f(Node(l, x, r)) = Node(map f l, f x, map f r)

(*filter ('a->bool)->'a tree ->'a tree*)
fun filter _ Empty = Empty
  | filter p (Node(l, x, r)) =
      if p(x) then Node(filter p l, x filter p r)
      else combine(filter p l, filter p r)
(*combine is some function we have to write *)

(*combine: 'a tree *'a tree -> 'a tree*)
fun combine(Empty, B) = B
  | combine(A, Empty) = A
  | combine(Node(l, x, r), B) = Node(combine(l, B), x, r)

val keepodds = filter (fn n=>n mod 2 = 1) 
keepodds: int tree->int tree
```
Span analysis of filter  
->First we need to determine span of combine  
  S_combine(d) = O(d)  
  S_filter(d) = c + S_filter(d-1) + S_combine(d-1)
              <= c2d + S_filter(d-1)
              = O(d^2)


