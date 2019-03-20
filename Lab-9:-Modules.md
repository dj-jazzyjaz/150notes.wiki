## Implementing Stack
```
signature STACK_T = 
sig
  exception Empty
  type 'a t
  val push: 'a -> 'a t -> 'a t [return a new stack with elem pushed on]
  val pop: 'a t -> ('a, 'a t) [return elem popped off with new stack]
end

structure Stack1: STACK_T = 
struct
  exception Empty
  type 'a t = 'a list
  fun push a s = a::s
  fun pop [] = raise Empty
    | pop x::s = (x, s)
  val size = List.length

val x = Stack1.size [] [NOT allowed since size not in signature]
val empty = []
val s = Stack1.push 2 empty [Allowed since transparent ascription]

structure Stack2:> STACK_T =
struct
  exception Empty
  val empty = []
  ...

Also need to add empty to signature of STACK_T

```

## Equality function
```
val s = Stack.empty
val s' = Stack.push 1 s
val(1, s") = Stack.pop s'

val x = Stack.pop s' [COMMON MISTAKE: s' isn't changed, so you can continue to pop]
[x = (1, [])]

signature EQ: 
sig
  type t
  val eq: t*t -> bool
end

structure IntEq: EQ = 
struct
  type t = int
  val eq = op=
end

val x = IntEq.eq(2, 2) [x = true]

structure RealEq: EQ = 
struct
  type t = real
  fun eq(x, y) = Real.abs (x-y) < 0.00001
end

val y = RealEq.eq(2.4, 1.4) [y = false]
```
## Print
```
signature PRINTABLE = 
sig 
  type t
  val toString: t->string
end

structure BoolPrint: PRINTABLE
struct
  type t bool
  fun toString true = "yes"
    | toString false = "no"
end

val x = Boolprint.toString(true)
print(x)   [prints "yes"]
```