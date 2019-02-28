Feb 28, 2019

### Exceptions
```
exception Divide
Divide: exn ["extensible"]
raise Divide: 'a
```
The type of the raise Divide must be 'a since it adapts to its purpose
The type of Divide is exn

```
fun rdiv(r1: real, r2: real): real =
  if Real.abs(r2) <= 0.00001 then raise Divide
  else r1/r2
```
In this case, raise Divide should return a real, so the 'a becomes a real.
```
rdiv(2.0, 1.0) -> 2.0
rdiv(2.0, 0.0) -> unhandled exception Divide
```
On strings,
```
[predefined] 
exception Fail of string    [Fail: string->exn]
exception RDiv of real      [Rdiv: real->exn]

Rdiv(0.01): exn
Raise Rdiv(0.01):'a-> Unhandled 
```
So, how do we handle exceptions?

```     
e0 handle p1 => e1 [p1 is pattersn that match exn]
        | p2 => e2  [e0, e1 .. en has a same type]
        | ...
        | pn => en
```
If e0 reduces to a value v that is the value of {above code snippet}
otherwise, e0 raises an unhandled exception, this handler will try to match it
If no p1 matches that exception, then the exception percelates out
```
{Block of code that raises (maybe) an exception}: string

handle Rdiv(r) => "oops" ^ Real.toString(r)
      | Divide => "oops"
      | Fail(s) => s
      | _ => "I don't know"
```
N-queens: try to place n queens on an n by n board
```
 _ _ _ _     _ _ _ _     _ _ _ _
|_|_|_|_|   |_|_|_|_|   |_|_|X|_|  
|_|_|_|_|   |_|Q|_|_|   |_|Q|X|_| Nowhere to place 3rd queen,
|_|_|_|_|   |_|_|_|_|   |_|_|X|_| backtrack
|Q|_|_|_|   |Q|_|_|_|   |Q|_|X|_|
             _ _ _ _     _ _ _ _     _ _ _ _ 
            |_|Q|_|_|   |_|Q|_|_|   |_|Q|_|X|
            |_|_|_|_|   |_|_|_|_|   |_|_|_|X|
            |_|_|_|_|   |_|_|Q|_|   |_|_|Q|X|
            |Q|_|_|_|   |Q|_|_|_|   |Q|_|_|X|
 _ _ _ _     _ _ _ _     _ _ _ _     _ _ _ _
|_|_|_|_|   |_|Q|_|_|   |_|Q|_|_|   |_|Q|_|_|  
|_|_|_|_|   |_|_|_|_|   |_|_|_|_|   |_|_|_|Q|
|Q|_|_|_|   |Q|_|_|_|   |Q|_|_|_|   |Q|_|_|_|
|_|_|_|_|   |_|_|_|_|   |_|_|Q|_|   |_|_|Q|_|
```
We want to write code to solve this!  

exception conflict   
[threat: decide if two queens at given positions threaten eachother]  
```
fun threat (i, j) (x, y) =    
    i = x orelse j = y orelse i+j = x+y orelse i-j = x-y
```
(*conflict: (int*int)->(int*int list)->bool*)
[given a potential position, can we place it based on a list of current placed queens]
```
fun conflict p = List.exists(threat p)
```
(*List.exists: ('a->bool)->'a list->bool)  

(* addqueen: int*int*(int*int) list ->(int*int) list  
[addqueen(i, n, Q) will place the remaining queens starting with the ith col   
or raise conflict if not possible  
i = ith column  
n = num bound  
Q = existing queen position in columns 1 to i-1]  

(* try: int->(int*int) list *)  
[try(j) will try to place the remaining queens starting from position (i, j)  
or raise conflict if not possible]  
```
fun addqueen(i, n, Q) = 
  let fun try j = 
    if conflict (i, j) Q then raise Conflict   [can't place queen at current position]
    else if (i = n) then (i, j)::Q             [can place queen and are done]
         else addqueen(i+1, n, (i, j)::Q)      [can place queen but not done]
    handle Conflict => if j = n then raise Conflict
                       else try(j+1)
  in
    try 1
  end
```
## Implementation using a success continuation
(* addqueen: int*int*(int*int list)->((int*int)list -> 'a)->(unit->'a)->'a *)  
```
fun addqueen (i, n, Q) sc f = 
  let fun try j = 
    let fun fnew () = if j=n then f() else try(j+1)
    in if (conflict (i, j) Q) then fnew() 
       else if (i=n) then sc ((i, j)::Q)
       else addqueen(i+1, n, (i, j)::Q) sc fnew

fun queens n = addqueen (1, n, nil) SOME (fn ()=>NONE)
```

## Another implementation
```
(*addqueens: int*int*(int*int)list->(int*int)list option *)
fun addqueens (i, n, Q):
  let 
    fun try j = 
      case (if conflict (i, j) Q then NONE)   [We case on the result of this if statement]
            else if i = n then SOME(i,j)::Q)
            else addqueen(i+1, n, (i, j)::Q) of
            NONE => if j = n then NONE else try(j+1)
          | SOME => result
```