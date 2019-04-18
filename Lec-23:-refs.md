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
  
fun deposit (r: int ref) (
```
The value of account is the ref cell, so the value of account never changes!  
We are only changing the content of the ref cell.  
This is analogous to an address in memory; the address always remains the same even if the contents change  

**Sequencing**  
(e1; e2; ... ; en)  
if e1:t and ... en:tn then (e1, .... en): tn
To evaluate (e1;...en): first evaluate e1, then e2... then en and if en->v then return v
