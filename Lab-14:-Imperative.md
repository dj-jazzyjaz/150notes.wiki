```
ref: 'a->'a ref   [create the cell]
!: 'a ref -> 'a   [get value from cell]
op := :'a ref*'a -> unit [changes value of cell]
(e1; e2)           [useful for printing]

Example
val x = ref 0 
!x = 0 
x := 5
!x = 5
(print("hello"); 5)
fun f [] = 0
  | f (x::xs) = (print("helpful"); 5)

val x = ref 7
val y = (x, x)
val () = let 
          val (y1, y2) = y
        in
          y1 := 14
        end 
We start with x = [7]
Then y = (x, x) = pointer to [7] twice
If you change y1 to 14, you change [7] to [14]
Now, x is [14]

local 
  val a = ref 1
  fun fact 0 = !a
    | fac n = (a := !a * n; fact(n-1))
end
Note: this is wrong! It works the first time but the ref cell is not being reset after

fun fact n =
  let
    val a = ref 1
    fun help 0 = !a
      | help n = (a:= !a*n, help(n-1))
  in
    help n
  end

val++ = fn a => (a := !a + 1)
fun fib_count n = 
  let 
    val count = ref 0
    fun fibs m = (++ count; fibs' m)
    and fibs' 0 = 0
      | fibs' 1 = 1
      | fibs' m = fibs (m-1) + fibs(m-2)
  in (!count, fibs n) end
```