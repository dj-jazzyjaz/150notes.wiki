Ephemeral data structures and mutation
new type t ref
if t is a type then t ref is a type

### Cell Functions
**Initialize/Create a cell**  
```ref e```  
  If e has type t then ref e has type t ref  
  To evaluate ref e:   
  1) evaluate e if e->v    
  2) create a cell [v] and store v into the cell, return the cell  

**Read a cell**  
```!e```    
  If e: t ref, then !e: t   
  To evaluate !e: evaluate e, if e->c (c is a ref cell)   
    then return the contents of c  

**Write to a cell**  
```e1 := e2```   
  If e1: t ref and e2:t, then e1:=e2: unit   
  To evaluate e1:=e2: evaluate e1 & e2, if e1->c (c is ref cell)  
  and e2->v, then change the contents of c to v, then return ()  

Example:
```
  val account = ref 100        [[100]/account]
  val a = !account       [100/a]
  val x = account := 200 [()/x] [[200]/account]
  val b = !account              [200/b] [100/a] (*a doesn't change!*)
  val checking = account        [[200]/checking] (*the same ref cell as account*)
  val _ = checking := 300       [[300]/checking][[300]/account] (*changes the ref cell*)
  val c = !checking             [300/c]
  val d = !account              [300/c]
  val savings = ref(!account)   [[300]/savings] (*this is a new cell*)
  val _ = savings := 150        [[300]/checking][[150]/savings]
  
fun deposit (r: int ref) (x: int):unit = 
  r:= !r + x 
[take a ref cell, at x to content of cell, put new val into ref cell]
```
The value of account is the ref cell, so the value of account never changes!  
We are only changing the content of the ref cell.  
This is analogous to an address in memory; the address always remains the same even if the contents change  

```
val _ = Seq.tabulate (fn 0 => deposit account 100
                       | 1 => deposit account ~50) 2
What is the value of account?
Bad!!
Could be 400, 250, 350, or anything else
Since Seq.tabulate is parallel
"race condition"
Depends on who does the store last!

"And here, everything is great" ~karl  [1st quadrant]

               Persistant data     |    Ephemeral data
             ----------------------|--------------------------------------
Sequential   |  pure functional    |       Ok
Programming  |  programming :)     | Harder to reason about correctness
-------------|---------------------|--------------------------------------
Parallel     |   Ok                |      Concurrency
Programming  |   Harder to reason  |      DRAGONS
             |   about performance |

Benign effects: may use effects internally but you can pretend its function, because
effects not observable

type graph = int -> int list
(* for every n, g(n) is the list of n's neighboars*)
val g = fn 1 => [2, 3] 
         | 2 => [1, 3]
         | 3 => [4]
         | _ => []

fun reachable (g: graph) (x: int, y: int): bool = 
  let 
    (* dfs: int->bool, dfs z return true if y is reachable from z, ow return false *)
    fun dfs z = (z=y) orelse List.exists dfs (g z)
  in dfs x
  end

Bug: can get stuck in loop forever if graph has cycle

fun reachable g (x, y) =
  let 
    val visited = ref nil
    fun dfs z = (z = y) orelse
                (not(List.exists (fn w=>w=z) (!visited))
                andalso (visited := z :: !visited;
                List.exists dfs (g z)))
  in 
    dfs x
  end
This code uses benign effects 

fun expose (stream s) = s ()
fun delay s = stream (memo s)
(*memo: (unit->'a)->(unit->'a) *)
fun memo (f: unit->'a):unit -> 'a =
  let
    val r: 'a option ref = ref NONE
  in
    fn () => (case !r of
              SOME x => x
            | NONE => let val x = f()
                      in
                        (r:= SOME x; x)
                      end
  end
```

**Sequencing**  
(e1; e2; ... ; en)  
if e1:t and ... en:tn then (e1, .... en): tn  
To evaluate (e1;...en): first evaluate e1, then e2... then en and if en->v then return v
