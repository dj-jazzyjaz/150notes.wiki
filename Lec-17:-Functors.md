Recall dictionary
## Dictionary
```
signature DICT = 
  sig
    [type key = 'b]
    type 'a entry = 'b * 'a [also concrete type]
    type ('b* 'a) dict [abstract]
    val empty: ('b * 'a) dict [returns an empty dictionary]
    val insert:('b * 'a) dict * entry-> ('b * 'a) dict [insert an entry into dictionary, replaces if key already exists]
    val lookup: ('b * 'a) dict -> 'b -> 'a option [NONE if doesn't exists, SOME(x) if exists]
```

## Version 3
```
[type class]
signature ORDERED = 
    sig
      type t
      val compare: t*t -> order
    end

structure INTLT: ORDERED = 
  struct
    type t = int
    val compare = Int.compare
  end

structure INTGT: ORDERED =
  struct
    type t = int
    fun compare (x, y) = Int.compare(y, x)
  end

structure STRINGLT: ORDERED =
  struct
    type t = string
    val compare = String.compare
  end

[Notice: we used ":", not ":>"]

signature DICT = 
  sig
    structure key: ORDERED
    type 'a entry = key.t * 'a [key.t is type of the key]
    type 'a dict  [abstract type]
    val empty: 'a dict 
    val insert: 'a dict * 'a entry-> 'a dict 
    val lookup: 'a dict -> key.t -> 'a option [lookup takes a key.t type!]
```
"Proscriptive"

```
structure IntLtDict: DICT = 
  struct
    structure key = INTLT
    type 'a entry = key.t * 'a
    ... (Same as before, with String.compare replaced with key.compare)
end
```
We need to reveal key.t, so we must use ":", not ":>". However, we don't want to reveal dict.
```
structure StringLtDict :> DICT where type key.t = StringLT.t 


functor TreeDict (K: ORDERED): DICT =
  struct
    structure key = K
    ... (Same as before)
  end 

structure IntLtDict = TreeDict (IntLt)
structure IntGtDict = TreeDict (IntGt)
structure StringLtDict = TreeDict (StringLt)

Since we aren't exposing the dictionary (not revealed), then
IntLtDict ~ IntGtDict 

type key = k.t 
key t replaced by key
key.compare replaced by k.compare
```
Lexigraphic order
```
functor PairOrder(structure Ox: ORDERED, structure Oy: ORDERED):> ORDERED where type t = Ox.t * Oy.t =
    struct
        type t = Ox.t * Oy.t
        fun compare ((x, y), (x', y')) = 
            (case Ox.compare (x, x') of 
                EQUAL => Oy.compare(y, y')
              | ord => ord)

grid = PAIR_ORDER(structure Ox = String.LT, structure Oy = IntLt)
structure board = TreeDict(grid)
val b1 = TreeDict(Board.empty, ("a", 0), fn x => x + 0.1)
b1: (real->real) board.dict 
```