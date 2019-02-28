Feb 7, 2019
```
Sorting: Divide and Conquer 
(also recall compare: int * int -> order, where datatype order = LESS|EQUAL|GREATER)

Example:
	Split:
          [9, 7, 5, 3, 4]
       [9, 5, 4]       [7, 3]      
     [9, 4]   [5]     [7]   [3]
    [9]  [4]   

    Merge:
    [4, 9]
      [4, 5, 9]      [7, 3]
          [3, 4, 5, 7, 9]

(*msort: int list -> int list 
  REQUIRES: true
  ENSURES: msort(l) is a sorted perumatation of L*) *Note: permuatation means you haven't changed the elements in the set
fun msort ([]: int list): int list = []
  | msort ([x]) = [x]
  | msort L = 
  let 
		val(A: int list, B: int list) = split L
	in
	   merge(msort A, msort B)
	end

(* split: int list -> int list * int list 
  REQUIRES: True
  ENSURES: split(L) -> (A,B) such that A @ B is a permutation of L 
  and length A - length B <= 1 

  merge: int list * int list -> int list
  REQUIRES: A and B are sorted
  ENSURES: merge(A, B) is a sorted permutation of A @ B
*)
fun split([]: int list): int list * int list =  ([], [])
  | split([x]) = ([x], [])
  | split(x::y::L) = 
    let 
      val (A: int list, B: int list) = split(L)
    in
      (x::A, y::B)
    end
fun merge([]: int list, B: int list): int list = B
  | merge(A, []) = A
  | merge(x::xs, y::ys) = 
    case compare(x, y) of
      LESS => x::merge(xs, y::ys)
    | EQUAL => x::y::merge(xs, ys)
    | GREATER => y::merge(x::xs, ys)

Analyze the Complexity:
Let n = length of L
W_split(0) = c0
W_split(1) = c1
W_split(n) = c2 + W_split(n-2)
W_split is O(n)
S_split is also O(n) (no significant parallelism)

Let n = length(A) + length(B) = length(A @ B)
W_merge = O(n)
S_merge = O(n) (at most 1 recursive call per function call, so no parallelism)

W_msort(0) = c0
W_msort(n) = c1 + W_split(n) + W_msort(n/2) + W_msort(n/2) + W_merge(n)
          <= c1 + c2*n + 2*W_msort(n/2)
          <= c3*n + 2*W_msort(n/2)

            c3*n/2                c3*n
        /           \
    c3*n/2        c3*n/2          c3*n
    /    \        /    \
c3*n/4 c3*n/4 c3*n/4 c3*n/4       c3*n
etc...

Total work at each level: c3*n
Number of levels: log(n)
W_msort(n) = O(nlogn)
S_msort(0) = c0
S_msort(n) = c1 + S_split(n) + S_msort(n/2)S_msort(n/2) + S_merge(n)
           = c1 + O(n) + max{S_msort(n/2), S_msort(n/2)} + O(n)
S_msort(n) <= c_3n + S_msort(n/2)
           <= c_3*n + c_3*(1 + 1/2 + 1/4 + ...)n
           = O(n)

(* msort: tree -> tree *)
fun msort Empty = Empty
  | msort(Node(L, x, R)) = Insert(x, merge(Msort L, msort R))

fun merge (T: tree): tree = SEE NOTES
Complexity:
d = depth of tree
merge uses O(d) calls to splitting function, with complexity O(d)
S_merge= O(d^2)
S_msort(0) = c0
S_msort(d) = c1 + max{S_msort(d-1), S_msort(d' where d' <= d-1) + 
             S_merge(d) + S_Ds(d)
          <= c1 + c2*d + c3*d^2 + S_msort(d-1)
          = O(d^3) which is O((logn)^3) for balanced trees

```
