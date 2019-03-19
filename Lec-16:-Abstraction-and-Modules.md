Abstraction and ML Modules
In ML:
  a signature-- interface
  a structure-- implementation
A queue:
  A FIFO datastructure
```
signature QUEUE = 
  sig
    type 'a q  [abstract]
    val empty: 'a q [returns and empty queue]
    val enq: 'a q * 'a -> 'a q  [takes in a queue and an element, returns a new queue]
    val null: 'a q -> bool  
    exception Empty
    val deq: 'a q -> 'a * 'a q  [Returns deq'd element and new queue. Raises Empty on empty queue.]
```
## First Implementation: use a single list
"Abstraction function": the list contains the elements of the queue in arrival order

```
structure Queue: QUEUE = [Note, ':' and ':>' are different]
  struct 
    type 'a q = 'a list
    val empty = nil
    fun enq(q, x) = q @ [x]
    val null = List.null
    exception Empty     [Make sure you declare exceptions in structure!]
    fun deq nil = raise Empty 
      | deq (x::q) = (x, q)
  end

val q2 = Queue.enq(Queue.enq(Queue.empty, 1), 2)
[q2: int Queue.q]
val (a, b) = Queue.deq q2 [a = 1, b = [2]]
val (a', b') = Queue.deq q2 [a' = 1, b' = [2]]
[Important: The Queue is functional, so calling deq doesn't change it]
```
### Transparent vs Opaque Ascription
```
':' transparent ascription- fills in everything in the signature with your structure. Defeats abstraction
':>' opaque ascription- purely abstracted, user can't see what's behind it

- b;
[Defined with ':']
val it = [2] [type: int Queue.q or int list]
[Defined with ':>']
val it = - [type: int Queue.q]
```
## Second Implementation: Use pair of lists (front, back)
Abstraction function: front @ rev back goes to the elems of queue in arrival order 
```
Struct Queue2 :> QUEUE =
  Struct
    type 'a q = 'a list * 'a list
    val empty = (nil, nil)
    fun enq ((f, b), x) = (f, x::b)
    fun null (nil, nil) = true
      | null _ = false
    exception Empty
    fun deq (nil, nil) = raise Empty 
      | deq (nil, b) = deq(rev b, nil)
      | deq (x::f, b) = (x, (f, b))
  end 

  [Note: this deq/enq has a better ammortized cost!]
```

## Dictionary
```
signature DICT = 
  sig
    type key = string [concrete type]
    type 'a entry = key * 'a [also concrete type]
    type 'a dict [abstract]
    val empty: 'a dict [returns an empty dictionary]
    val insert:'a dict * 'a entry-> 'a dict [insert an entry into dictionary, replaces if key already exists]
    val lookup: 'a dict -> key -> 'a option [NONE if doesn't exists, SOME(x) if exists]

Abstraction fn: a tree containing exactly the entries in the dictionary 
Representation invariant: the tree is sorted by key, no duplicate keys

structure BST :> DICT = 
  struct
    type key = string
    type 'a entry = key * 'a
    datatype 'a tree = Empty | Node of 'a tree * 'a entry * 'a tree
    type 'a dict = 'a tree
    val empty = Empty
    fun insert (Empty, e) = Node(Empty, e, Empty)
      | insert (Node(L, e' as (k', _), R), e as (k, _)) = 
          case string.compare (k, k') of 
            EQUAL => (Node(L, e, R))                        [Replace e' with e]
          | LESS => (Node(insert(L, e), e', R))             [Insert e into left tree]
          | GREATER => (Node(insert(L, e', insert(R, e))))  [Insert e into right tree]
    fun lookup Empty _ = NONE
      | lookup (Node(L, (k', v'), R)) k = 
          case string.compare (k, k') of
            EQUAL => SOME(v')       [You found the key, so return v']
          | LESS => lookup(L, k)    [Look in the left tree]
          | GREATER => lookup(R, k) [Look in the right tree]
```

Key bug: this datatype is not exposed, but people may try to pattern match on BST tree using Empty. Empty will catch everything since it's just a standard identifier. You don't have access to the underlying Empty, so don't try to use it!