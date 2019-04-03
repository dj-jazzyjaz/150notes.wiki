Lab 10  
April 3

Sequences
Pros: parallel  
Cons: fixed sized  
      pattern  
      Seq.cons not constant time  

```
                                          Work   Span
tabulate: (int->'a)->int->'a seq          O(n)  O(1) 
nth:      'a seq->int->'a                 O(1)  O(1)
filter:   ('a->bool)->'a seq->'a seq      O(n)  O(log n)
reduce:   ('a*'a->'a)->'a->'a seq->'a     O(n)  O(log n)
map:      ('a->'b)->'a seq->'b seq        O(n)  O(1)
```
Rev
```
val rev: 'a Seq.seq-> 'a Seq.seq =
  fn s=> let val n = Seq.length s
         in Seq.tabulate (fn i=>Seq.nth s (n-i-1))
         end
[Tabulate a new list via the function that gives take i and gives n-i-1th element]
```
Max Index
```
Seq.enum: <1, 5, 4, 2> => (0,1) (1, 5) (2, 4) (3, 2)
val fst = fn (a, _) => a
val combine = fn((a, b), (c, d)) => if (b < d) then (c, d) else (a, b)
val maxIdx = fn s=> fst (Seq.reduce1 combine (Seq.enum s))   

[Reduce the sequece by only keeping highest val in each tuple pair until there is one tuple remaining]
```