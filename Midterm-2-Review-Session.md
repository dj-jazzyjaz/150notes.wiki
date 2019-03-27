Sublist 

```
[] sublist of []
if a sub b, then a sub x::b
if a sub b, then x::a sub x::b

findSublist: 'a list -> 
             ('a list -> (unit -> 'b)->(unit->'b)->'b)->
             (unit->'b)->
             (unit->'b)->
             'b
if p x s k ~= s(), p accepts x
if p x s k ~= k(), p rejects x

REQUIRES: for all x, p accepts or rejects x
ENSURES: if exists y sub x, p accepts y, then findSublist x p s k ~= s()
         otherwise, findSublist x p s k ~= k()
fun findSublist [] p s k = p [] s k 
  | findSublist (x::xs) p s k =
    findSublist xs p s (fn ()=> findSublist xs (fn l => p(x::l)) s k)

BC: WTS if there exists y sub [], then findSublist [] p s k ~= s(), else k()
IH: If for all p there exists y sublist of xs, p accepts y, then
findSublist xs p s k ~= s(), otherwise ~= k()
IS: WTS if exists y sub x::xs that p accepts, then fS (x::xs) p s k ~= s(), otherwise k()
```
Proof
```
fun foldr g z [] = z
  | foldr g z (x::xs) = g(x, foldr g z xs)

fun foldrCPS g z [] s = s z
  | foldrCPS g z (x::xs) s = foldrCPS g z xs (fn res=>s(g(x, rec)))

Prove foldrCPS g z L s ~= s(foldr g z L)
BC: L = []
    foldrCPS g z [] s
    ~= s z
    ~= s (foldr g z [])
IH: foldrCPS g z xs s ~= s(foldr g z xs)
IS L = x::xs
foldrCPS g z (x::xs) s 
~= foldrCPS g z xs (fn res => s(g(x, res)))
~= (fn res => s(g(x, res))) (foldr g z xs) By IH
~= s(g(x, foldr g z xs))
~= s(foldr g z x::xs)) 
```
Staged computation
```
(*find: int list -> int list) 
Bad: sorted must be computed everytime you try to find an n in xs
fun find xs n =
  let
    val sorted = sort Int.compare xs
  in
    binarySearched sorted n
  end

Good: create a lambda based on xs that will find the n. xs will only need to be sorted once
fun find xs = 
  let
    val sorted = sort Int.compare xs
  in
    fn n => binarySearch sorted n
  end
```
Combinators
```
infix ++ 
fun f ++ g = (fn x => f x + g x)
op ++: ((int -> int)*(int->int))->int->int
(fn x => x + 1) ++ (fn x => 2x) 
~= fn y => 3y + 1
NOTE: the top function does NOT evaluate to the bottom one
It evaluates to (fn y => (fn x => x+1)y + (fn x =>2x)y)   ? [**Double check**]
```
Type question with composition
```
fun f o g = fn x => f(g(x))
op o: ('b->'c)*('a->b')->'a->'c

foldl op o
foldl: ('a  * 'b->      'b)->'b    ->'a list ->'b 
      (b->c) (b-> c) (b->c)  (b->c)  

Recall
1) e is valuable if exists a value v such that e evals to v
2) e:a->b is total if for all values x:a, e x is valuable (doesn't loop)
3) if e is valuable, then (fn x=>e') e ~= [e/x] e'
4) for functions e:a->b, e': a->b, e~= e' if for all values x:a, e x ~= e' x
5) fun f o g = fn x => f(g x)

Theorem
for all types a, b, c, d
for all total values f: c->d, g: b->c, h:a->b
*fact that they are total/values isn't necessary, but makes proof easier
(f o g) o h ~= f o (g o h)
Let x:a be arbitrary value
((f o g) o h) x 
~= ((fn x => f(g x)) o h) x [to use #3, f is a value and g is a value; def of o #5]
~= (fn x => (fn x=> f (g x)(h x))) x [to use #3, (fn x=> f(g x)) is a value; def of o #5]
~= (fn x => f(g x)) (h x) [By #3, x is a value]
~= f(g(h x)) [By #3, h is total]
```
Regex
```
Times(Zero, Char #"c") = Zero
Plus(Zero, r) = r
Star(Zero) = One

fun red r =
  case r of
    Plus(r1, r2) => case (red r1, red r2) of
      (Zero, r2) => r2
      (r1, Zero) => r1
      (r1m r2) => Plus(r1, r2)
  | Times(r1, r2) => case (red r1, red r2) of 
      (Zero, _) => Zero
      (_, Zero) => Zero
      (r1', r2') => Times(r1', r2')
  | Star r1 => case red r1 of 
              Zero => One
              r1' => Star r1'
  | _ => r
```
