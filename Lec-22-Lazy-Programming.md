```
Infinite Data Structures
-streams
-lazy (demand-driven computation)

Suppose f is an expression of type z->z'
What is the difference between f and fn x => f x?
                               |     |__________|
                                         value

fun loop (): z->z' = loop()
(*loop: unit->z->z' *)
loop ()
fn x => loop () x

A suspension of type t is a function of type unit->t
Forcing a suspenion means applying it to ()

signature STREAM =
  sig
    type 'a stream (*abstract*)
    datatype 'a front = Empty | Cons of 'a * 'a stream
    val expose: a stream -> 'a front
    val delay: (unit -> 'a front) -> 'a stream

    (*utilities*)
    val empty: 'a stream
    val cons: 'a * 'a stream -> 'a stream
    val map: ('a->'b)->'a stream->'b stream
    val filter: ('a->bool)->'a stream->'a stream
    val take: 'a stream * int -> 'a list
  end

structure Stream: STREAM = 
  struct
    datatype 'a stream = Stream of unit -> 'a front
    and 'a front = Empty | Cons of 'a * 'a stream

    [Suppose x: 'a, s: 'a stream
    stream (fn () => cons(x, s))
                      |'a front|
               |unit ->'a front| 
    | 'a stream                |  ]

    fun expose (Stream s) = s () 
    val delay = Stream
    val empty = delay (fn () => Empty)
    fun cons(x, s) = delay (fn () => Cons(x, s)) 
    fun map f s = delay (fn () => case (expose s) of 
                                  Empty => Empty  
                                | Cons(x, rest) => Cons(f x, map f rest)
    (* alternative *)
    fun map f s = delay (fn () => map' f (expose s))
    and map' f Empty = Empty 
      | map' f (Cons(x, rest)) = Cons(f x, map f rest) 

    fun filter p s = delay (fn () => filter' p (expose s))
    and filter' p Empty = Empty
      | filter' p (Cons(x, rest)) = 
          if p x then 
            Cons(x, filter p rest)
          else
            filter' p expose(rest)

    val negs = S.filter (fn n => n < 0) nats
  end

[Stream of 1's: 1, 1, 1, 1...]
fun ones' (): int S.front = S.Cons(1, S.delay ones')
val ones = S.delay ones'

[1, 2, 3, ...]
fun nats' (x: int) (): int S.front = S.Cons(x, S.delay(nats'(x+1)))
val nats = S.delay(nats' 0)

[Take apart streams via pattern matching]
val(S.cons(n0, s)) = S.expose(nats)
(* [0/n0, 1, 2, 3, .... /s] *)
val(s.cons(n1, _)) = S.expose(s)
(* [1/n1] *)

val negs = S.filter (fn => n < 0) 
[Loops forever!]

Sieve of Eratosthenes
Take a nat number
Cross out all multiples

fun notDivides p q = q mod p <> 0 
fun sieve s = s delay (fn () => seive' (S.expose s))
and sieve' S.Empty = S.Empty
  | sieve' (S.Cons(p, rest)) = S.cons(p, sieve(S.filter (notDivides p) rest))

val primes = sieve(S.map (fn n=>n+2) nats)
S.take (primes, 5) -> [2, 3, 5, 7, 11]

"I think this code is uh... really nice" ~Karl 
```