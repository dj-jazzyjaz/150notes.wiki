## Abstractions

```
match: regexp ->     char list -> (char list -> bool) -> bool
       [expression]  [matcher for particular expression]

type matcher = char list-> (char list -> bool) -> bool

REJECT: matcher
ACCEPT: matcher
CHECK_FOR: char->matcher
ORELSE: matcher * matcher -> matcher
THEN: matcher * matcher -> matcher
REPEAT: matcher -> matcher

FAIL: (char list -> bool) -> bool
val FAIL = fn _ => false
val REJECT = fn cs => fn _ => FAIL [doesn't matter what the string/continuation is, just reject]
val ACCEPT = fn cs => fn k => k(s)
fun CHECK_FOR (a: char): matcher =  [want to see if first value of character string (cs) matches with a]
  fn [] => FAIL 
   | c::cs' => if (a=c) then ACCEPT cs'
               else FAIL
infix 8 ORELSE
infix 9 THEN

[try the first matcher, if it doesn't work, try second matcher]
fun (m1 ORELSE m2) = fn cs => fn k => m1 cs k oresle m2 cs k

[try first matcher, match the rest of cs to m2]
fun (m1 THEN m2) => fn cs => fn k => m1 cs (fn cs' => m2 cs' k)

[make a Klein star. L(r*) = L(1+rr*)]
fun REPEAT (m: matcher): matcher = 
fn cs => fn k => 
  let fun f (cs': char list): bool =
    k cs'   [try to accept, like the 1]
    orelse m cs' f [try to match to m (the r), pass the rest on to f (the r*) (continuation)]
  in 
    f cs
  end
(*assume standard form, if we call m, its continuation will have less characters since we pulled them off *)

fun match (r: regexp): matcher = 
  case r of 
    Char a => CHECK_FOR a
  | One => ACCEPT
  | Zero => REJECT
  | Plus(r1, r2) => match r1 ORELSE match r2 
  | Times(r1, r2) => match r1 THEN match r2
  | Star(r') => REPEAT match r'

fun accept r cs = match r cs L match

accept: regex->string->bool
match: (char list)->(char list->bool)->bool
fun accept r s = 
  let 
    val m = match r
  in
    fn s => m (String.explode s)  List.null
              [char list]         [continuation: rest of the string should be empty if successfully matched]
  end
```