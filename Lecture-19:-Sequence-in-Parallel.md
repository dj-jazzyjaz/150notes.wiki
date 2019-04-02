Parallelism

Parallelsim vs concurrency
Concurrency is non-deterministic. Processors may touch the same data. Multiple threads, deal with conditions  
Parallelism is deterministic- make the computation more efficient by breaking it up into different processors that don't overlap  
Can we done in a code-independent manner

Cost graph: tool for reasoning about code and figuring out how well it can be parallelized  
A directed acyclic graph with a distinguished source and sink
```
Example:
       (1+2)+3
       /     \
      1+2     3
     / \     /
    1   2   /
     \ /   /
      3   /
       \ /
        6 
      
      /\
     /\ \
     \/ /
      \/
Fork: computation splits
Joint: bring branches back together

Types of Cost Graphs:
(1) A single expression
.   <-- both source and sink

(2) Sequential composition
 G1 
 |    "Do G1, then do G2"
 G2 
G1's source is overall source
G2's sink is overall sink
We connect G1's sink to G2's source

(3) Parallel composition
  .   <-- source
 / \
G1 G2  <-- Do G1 and G2 at the same time
 \ /
  .   <-- sink
Source connects into G1's and G2's source
G1's and G2's sink connect to overall sink

Work of compuation = # of nodes in cost graph
Span of computation = # of nodes in longest path in the cost graph

(1+2)+(3+4)
      top
      / \
     l   r  
    /\  /\
    1 2 3 4
    \/  \/
     l'  r'
      \ /
    bottom
Work = 10
Span = 5

What if we only had 2 processors?
time | p1   | p2
----------------
 1   | top  |
 2   | l    | r
 3   | 1    | 2 
 4   | 3    | 4
 5   | l'   | r'
 6   |bottom|
 6 computations
```
Brent's theorem: Suppose computation has work W, span S, we have P processors  
There exists a schedule running in O(max(W/P, S))
If you evenly distribute all computation among the P processors, you can do at best W/P
If you have an inifinite amount of processors, it will take at least S

## Sequence
```
signature SEQUENCE =
  sig
    type 'a seq [abstract]
    val empty: unit->'a seq [note that we are using a function initializer]
    exception Range
    val tabulate: (int->'a)->int->'a seq 
    [takes a function and length n, and gives sequence f 0, f 1 ... f n]
    val length: 'a seq->int
    val nth: 'a seq->int->'a 
    val map: ('a->'b)->'a seq->'b seq
    val reduce: ('a*'a->'a)->'a->'a seq->'a 
  end

Note:
<x1, ..., xn> ~= <y1, ..., ym>
iff n=m and each xi = yi

signature Seq :> SEQUENCE = 
    Seq.empty ()   ~= <> [in our notation]
    Seq.tabulate f n ~=  <f(0), ..., f(n-1)> if n >=0 (otws raise Range)
      
    Cost graph spec of tabulate:
      source 
     / |    \
    G0 G1... Gn-1    where Gi is the cost graph of f(i)
     \ |     /
       sink
    Work: O(n)
    Span: 3 = O(1)
    Assuming that G's are constant

    Seq.length <x1,...,xn> ~= n
    Spec: .
          |             
          . 
    Based off this specification, we know we can't use lists since length of list is O(n) 
    This is requiring constant

    Seq.nth <x0 .... xn-1> i ~= xi
    Spec: .
          |
          .

    Seq.map f <x1 ... xn> ~= <f(x1)...f(xn)>
    Spec:
      source 
     / |    \
    G0 G1... Gn-1  
     \ |     /
       sink

    *fold: Note that we cannot do any useful parallelism! However, if we constrain the function to be associative. We call this _reduce_

    Seq.reduce f z <x1...xn> ~= x1 & x2 & ... & xn & z
    where f is associative and x & y = f(x, y)

          sequence
          /// |\ \
          \/\/\/\/
           \/  \/    O(logn) levels
            \  / 
            output   
O(n) work
O(logn) span
f is constant
w & s
```