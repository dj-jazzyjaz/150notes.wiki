Feb 12, 2019
### Polymorphism and Type-Inference
```
'a: "alpha"
datatype 'a list = nil | :: of 'a * 'a list
infixr :: (* Declare :: as a right-associative infix operator *)

(nil pretty prints as []) 
[]: 'a list
1 :: []: int list 
```
  Now, you have "specialized" the alpha list. 
  The 'a has been specialized to int
              or instantiated
  Can't change it back or to a different type!
true :: 1 :: nil: doesn't typecheck

```
[[1], [2, 3], [~7]: int list list
[[], []]: alpha list list- the original alpha list became more specialized by being an alpha list list
[7]::[[],[]]: int list list, pretty prints as [[7],[],[]]

datatype 'a tree = Empty | Node of 'a tree * 'a * 'a tree

Node(Empty, fn x=>x+1, Empty): (int->int)tree
Empty: 'a tree

(*trav: 'a true -> 'a list 
  REQUIRES: true
  ENSURES: trav(T) returns a list consisting of the elements of T as encountered in an in-order traversal
*)
fun trav(Empty: 'a tree): 'a list = nil
  | trav(Node(l, x, r)) = trav l @ (x::trav(r))
```
Note: nothing has changed for pattern matching, except type annotations are now polymorphic

Remember: x::xs: t list if x:t and xs:t list
```
(*zip: 'a list* 'b list -> ('a * 'b) list
  REQUIRES: true
  ENSURES: zip([a1, ..., am], [b1, ... bn]) = [(a1, b1), (a2, b2), ... (al, bl)] with l = min{m, n}
*)
fun zip([]: 'a list, _:'b list): ('a * 'b list) = []
  | zip(_, []) = []
  | zip(x::xs, y::ys) = (x, y)::zip(xs, ys)

datatype 'a option = NONE | SOME of 'a
(*lookup: (('a*'a) -> bool)* 'a * ('a*'b)list -> b' option 
  Takes in a equality function, some 'a and a list with ('a, 'b) pairs
  Output NONE is 'a is not in the list, and SOME 'b if ('a, 'b) is in the list*)
fun lookup(eq: 'a*'a->bool, x: 'a, []:('a*'b) list): 'b option = None
  | lookup(eq, x, (v, b)::rest) = if eq(x, v) then SOME(b)
                                  else lookup(eq, x, rest)

val L:(string * int) list = zip(["a", "b", "c"], [1, 2, 3, 4, 5])
(*[[("a", 1), ("b", 2), ("c", 3)]/L]*)
lookup(op =, "d", L) (*Note: we can use "op ="" to represent the function of equals between strings*)
                     (*"op" takes an infix operator and turns into into a function, "unfixing" it. i.e., 3 + 4 ~= (op +)(3, 4) *)
                     (* In this context, it is the same as fn(a: string, b:string) => a=b *)
                     (* As long as we have an equality function for our polymorphic type, fn(a: "a, b: a") => a=b) we are good *)

=> NONE
lookup(op =, "b", L) => SOME(2)
```
Eqaulity types: int, string, bool, char, unit 
and any finite user defined data type, 
and any types built (products, not functions) from these

***
```
fun increment x = x + 1 
  increment: int -> int
(*SML tries to assign a most general type to an expression value based on whatever constraints there are *)

fun fst(x, y) = x (*fst: 'a * 'b -> 'a)

fun outer(x, y, z) = 2 * (x + z) 
  outer: int*'a*int -> int

fun outer'(x, y, z) = x + z 
```
  Candidates: 
    outer': int*'a*int -> int
    or outer': real*'a*real -> real
  Solution: SML automatically assumes +, -, etc applies to ints unless explicitly typed
```
fun outer'(x:real, y, z) = x + z

fun f x = f x 
  f: 'a -> 'b

fn x => f(x+1): int -> 'a

fun g x = g(g(x))
  g: 'a -> 'a because return type of g must be the same as arg type

fun id x = x
  id: 'a -> 'a
  Only function that doesn't loop forever that has type 'a -> 'a
```
*NOTE: function application left associates!
```
f g x => (f(g))x

id id 7 => (id id) 7 => id 7 => 7
```