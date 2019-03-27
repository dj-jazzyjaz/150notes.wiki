Lecture 18
3/26/2019
Red Black Trees

signature DICT
[use the string dictionary]
key: string
entry: key * 'a
type 'a dict
empty
lookup 
insert

```
datatype 'a dict = 
  Empty
| Red of 'a dict * 'a entry * 'a dict
| Black of 'a dict * 'a entry * 'a dict
```
## Red Black Trees
** RBT Invariants ** 
1) tree is sorted on key  
2) If red, children black  
3) Every node has well-def black height, # black nodes on any path from root is same  

*You get a tree that is rougly balanced*  
depth <= 2log_2(|nodes|+1)  

Sometimes when adding a node, you get a red-red violation  
Perform a rotation. (4 types)
```
Restore Left: (z is black, x and y are red)
    z   z        y
   /   /        / \
  y   x    ==> x   z
 /    \
x      y
Restore right:
Mirror 
```
If the root node is red, you can change it to black (adds 1 to **every** path)

Almost RBC (ARBT) Invariants:
1 and 3 the same
2: Red **root** may have **one** red child

## Insert and restoring balance
```
restoreLeft: 'a dict -> 'a dict
REQ: d is RBT or d's root is black, left is ARBT, right is RBT
ENS: restoreLeft(d) is RBT that sats invariants (w/ same black height as d)
fun
    restoreLeft
        (Black(Red(Red(d1, x, d2), y, d3), x, d4)) =
            Red(Black(d1, x, d2), y, Black(d3, s, d4))
        [*insert mirrored version*]

insert: 'a dict * 'a entry -> 'a dict
REQ: d is RBT 
ENS: entry is inserted and RBT invariants are held

ins is locally declared as a part of insert
ins: 'a dict -> 'a dict
REQ: d is RBT
ENS: inserts into d, where
ins(Black(t)) is a RBT, 
ins(Red(t)) is an ARBT

fun insert d e
    let 
        fun ins Empty = Red(Empty, e, Empty)
          | ins (Black(l, 'e as (k', _), r)) = 
            (case String.compare(k, k') of
              EQUAL => Black(l, e, r) (*replace*)
            | LESS => restoreLeft(Black(ins(l), e', r))
            | _ => restoreLeft(Black(l, e', ins(r))))
          | ins (Red(l, 'e as (k', _), r)) =              
            (case String.compare(k, k') of
              EQUAL => Red(l, e, r) (*replace*)
            | LESS => Red(ins(l), e', r)
            | _ => Red(l, e', ins(r))   
            [We don't need to do restoreRight because spec of ins gauarentees if root red, both L and R are black. Thus if we insert into and L and R, we are gauranteed a tree RBT. Thus, at most L or R becomes red so we have ARBT.]            
    in
        case ins(d) of 
            Red(t as (Red _, _, _)) => Black(t)
          | Red(t as (_, _, Red _)) => Black(t)
          | d' => d' 
    end 
```
Lookup:  
```
lookup
[use mutual recursion]
```

## Sample Usage
```
structure RBT :> Dict = struct .. end
val r1 = RBT.insert(RBT.empty, ("a", 1))
ML prings: val r1 = 0 : int RBT.dict

val r2 = RBT.insert(r1, ("b", 2))
val look2 = RBT.lookup r2
Then look2: RBT.key -> int option [look2 is the function based on our dictionary r2]
look2 "a" => SOME 1
look2 "c" => NONE
```

Practice Midterm Problem
(* COMPOSE: ('a->'a) list -> 'a -> 'a 
REQ: true
ENS: COMPOSE [f1...fn] ~= f1 o f2 ... o fn
fun COMPOSE [x] = x
  | COMPOSE x::xs = x o COMPOSE xs

fun COMPOSE l = foldr op(o) (fn x=>x) 

  