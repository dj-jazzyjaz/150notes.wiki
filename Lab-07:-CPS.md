Lab 07

CPS:  
Function takes in continuations  
Calls to functions with continuations ust be tail calls  
Only calls continuations in tail calls  

```
let
  val x = foo 4 s
in
  x + 5 
end 

let
  val x = foo 4 s
in
  case x of 
  5 => ---
  4 => ...
end 
```
Can't do these things! Can't have any other computations after passing it on/shouldn't be altering the result.

```
fun search _ Empty _ k = k()
  | search p (Node(l, x, r)) s k = 
    let
      val left = search p l SOME (fn () => NONE)
      val right = search p r SOME (fn () => NONE)
    in
      case (px, left, right) of
        (true, _, _) => s x
      | (_, SOME y, _) => s y
      | (_, _, SOME y)=> s y
      | _ => k()
    end

fun searchCPS p (Node(l, x, r)) s k =
  if p(x) then s(x) else
  searchCPS p l s (fn () => searchCPS p r s k)  
```

### Accumulation
```
(*fact int->(int->'a)->'a *)  factCPS n s ~= s(fact n)
fun fact 0 s = s 1
  | fact n s = fact(n-1) (fn res => s(n*res))

                          continuation      
(*map: ('a->'b)->'a list->('b list->'c)->'c *)
(*ENS: map f xs s ~= s map f xs)
fun map f [] s = s []
  | map f (x::xs) s = map f (xs)(fn res => s((f x)::res))
```
### Control flow
```
datatype direction = LEFT | RIGHT 
(*searchPath: ('a->bool)->'a tree->(direction list -> 'b)->(unit->'b)-> 'b *)
fun searchPath _ Empty _ f = f()
  | searchPath p (Node(l, x, r)) s k = 
    if p x then s []
    else searchpath p l (fn res=>s(LEFT::res))     [try searching in left subtree]
    (fn ()=>searchPath p r (fn res=>s(RIGHT::res)) [failure continuation for search left]
    f)  
```