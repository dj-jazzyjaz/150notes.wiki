Feb 26, 2019
Lec 12

## Continuations
CPS: Continuation passing style

```
(3+4)*5

add 3 4: {pass the result r to the computation  
         {mult r 5: {pass the result r' to a return  
                    {
```

We can think of this as the continuation of the addition  
We can think of the next part as the continuation of multiplication

```
fun add x y k = k(x + y)
fun mult x y k = k(x*y)

Type: int->int->(int->alpha)->alpha
```
Do the addition/multiplication and pass the result to some other computation k

```
add 3 4 (fn r=>mult r 5 (fn r' => r')) (=> 35)
add 3 4 (fn r=>mult r 5 Int.toString)  (=> "35")
```
You can think of this like "pipes"
***
### Example 1
```
(*sum : int list->int *)
fun sum [] = 0
  | sum x::xs = x+sum xs

(*tsum: int list * int -> int *)
fun tsum ([], acc) = acc
  | tsum (x::xs, acc) = tsum(xs, x+acc)

Continuation version:
(*csum: int list -> (int->'a)->'a) 
  ENSURES: csum L k ~= k(sum L) *)
fun csum [] k = k(0)
  | csum x::xs k = csum(xs, (fn s => k(x+s)))

val sum = foldl op+ 0
*foldl is tail recursive*

csum [2,3] (fn s => s)
~= csum [3] (fn s' => (fn s => s)(2+s'))
~= csum [] (fn s" => (fn s' => (fn s => s)(2+s'))(3+s"))
~= (fn s" => (fn s' => (fn s => s)(2+s'))(3+s"))(0)
~= (fn s' => (fn s => s)(2+s'))(3+0)
~= (fn s => s)(2+3)
~=5
```

### Example 2
```
(*inorder: tree * int list -> int list *)
fun inorder (Empty, acc) = acc
  | inorder (Node(l, x, r), acc) = inorder(l, x::inorder(r, acc))

(*treematch: tree->int list-> bool *)
fun treematch T = inorder(T, nil) = L

L = L1 @ L2
    x
  /   \
Left  Right
(L1)  (L2)

(*prefix: tree->int list->(int list->bool)->bool *
  REQUIRES: k is total
  ENSURES: prefix T L k ~= true if L ~= L1 @ L2 s.t. 
  L1 is the inorder traversal of T 
  and k(L2) ~= true.
  otherwise, false)
fun prefix Empty L k = k(L)
  | prefix (Node(left, x, right)) L k = 
      prefix left (fn [] => false        [return false if [] since we haven't matched x]
                    | x::xs => (x = y) andalso prefix right ys k)

Peel off a "prefix" from the left subtree and pass the rest to the continuation

fun treematch T L = prefix T L null [null checks if list is empty]
```
### Example 3
```
                              success c   failure c
(*search: ('a->bool)->'a tree->('a->b')->(unit->b')->b')
  REQ: p, sc, f are total
  ENS: search p T sc f ~= {sc(x)  [for the first x in T st p(x) holds]
                          {fc(x)
*)
fun search _ Empty _ f = f(x)
  | search p (Node(l, x, r)) sc f = 
      if p(x) then sc(x)
      else search p l sc (fn () => search p r sc f)

fun findeven T = search (fn n=>n mod 2 = 0)     [search condition]
                        T                       [tree]
                        Int.toString            [success continuation]
                        (fn ()=> "None found")  [failure continuation]
```