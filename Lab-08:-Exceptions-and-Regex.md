Lab 08
March 6, 2019
Exceptions

```
let
  exception situation
  exception theRoof
in
  "enjoy break" ^ (raise theRoof) handle theRoof => "anything- Brian"
end

Result: "anything -Brian"
```

```
let
  exception situation
  exception theRoof
in
  "enjoy break" ^ (raise theRoof) handle Situation => "anything- Brian"
end

Result: Unhandled exception
```

```
let
  exception theRoof
in
  "enjoy break" ^ (raise theRoof) handle situation => "anything- Brian"
end

Result: "anything -Brian"
We can pattern match since "situation" is just a placeholder variable name now
```

```
Fail: string->exp 
let exception S of String
("foo")^(raise "bar")handle s => string
```

***
## Regular Expression
```
datatype regexp = 
  One
| Zero
| Char of char
| Plus of regexp*regexp
| Times of regexp*regexp
| Star if regexp

L(1) = {""} = {Epsilon}  [Empty string]
L(0) = {}                [Empty set]
L(c) = {c}               [Single character]   
L(r1+r2) = {s: s in r1 or s in r2}                 [Or]
L(r1*r2) = L(r1r2) = {s1s2: s1 in r1 and s2 in r2} [And/Concatenate]
L(r*) = {s1s2...sn: for all i in [n], si in L(r)}  [Language star. Note, we can have n=0, 
                                                    so empty always in L(r*)]      
```

## Examples
```
L1: set of strings w/o two consecutive "a"s
L((a+b)*aa(a+b)*)

L2: set of strings w/o two consecutive "a"s
L((a+1)(b+ba)*)
[We can start with a or nothing, then afterwards we can add b or ba]
```