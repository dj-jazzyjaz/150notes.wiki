Lab 13
Streams

```
[from signature]
type 'a stream
datatype 'a front = Empty | Cons of 'a * 'a stream

[from structure]
datatype 'a stream = Stream of unit -> 'a front
and 'a front = Empty | Cons of 'a * 'a stream

delay: ()->'a front
delay = stream

expose: 'a stream -> 'a front
expose (S d) = d ()
where d: () -> 'a front

fun append (s1, s2) = S.delay (fn () => append'(S.expose s1, s2)
and append' (S.Empty, s2) = S.expose s2
  | append' (S.Cons(x, xs), s2) = S.Cons(s, append(xs, s2))


    f0 f1 f2 f3 f4...
L =       f0 f1 f2...
           +  +  +
tailL=    f1 f2 f3...
combined= f2 f3 f4...

fun fibs a b = Stream.delay (fn() => fibs' a b)
and fibs' a b = Stream.Cons(a, Stream.delay(fn () => 
                    Stream.Cons(b, Stream.delay (fn()=>
                        let
                          val L = fibs a b
                          val tailL = Stream.tl L  [tail takes off first element]
                          val combined = Stream.map op+ 
                                        (Stream.zip(L, tail L))
                        in
                          Stream.expose combined
                        end
```