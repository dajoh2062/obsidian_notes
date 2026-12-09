

## 2022

### 1:

False: must follow the functional paradigm.

### 2:

If without else


### 3:

```
proc {Fibonacci N ?Result}
	if N=<2 then Result=1
	else
		{Fibonacci N-1 R1}
		{Fibonacci N-2 R2}
		Result = R1 + R2
	end
end
```



### 4:

![[{7F32C1F5-CFDD-40B5-BA64-549BF8B9150A}.png]]

### 5:

1: Unrestricted
2: Regular
3: Context sensitive
4: Context free

### 6:

A ::=  B | A C A
B :: =   Int | B D B
D ::= "\*"
C ::=  "+"

### 7:
Unification may push a new semantic statement to the stack

### 8:

![[{CAA56105-EA76-4EEC-8BA0-2A61412B25EA}.png]]

### 9:

![[{EF4C8B90-5CC7-49F0-B3E1-B0ED0A2F4C30}.png]]

### 10:

```
fun {Sum1 N}
	local Iterate in
		fun {Iterate N Partial}
			if N < 1 then Partial
			else {Iterate N-1 Partial+N}
			end
		end
		{Iterate N 0}
	end

end
```

### 11:
![[{3C37DCD2-8CEA-4378-B284-B1D16D0853FF}.png]]


### 12:

![[{D3F1380E-6982-4829-A864-A8FB0F851DE0}.png]]

### 13:


```
fun {Filter List Criterion}
	{Foldright 
		List
		nil
		fun{$ X} X end
		fun{$ Head Tail} 
			if {Criterion Head} then 
				Head|Tail
			else
				Rest
			end
		end
	}
end
```


### 14:

Introducing threads requires modifications to the abstract machine


### 15:

True, palindrome.



## 2023

### 1:

Declarative means the program always produces the same result, or fails. This also entails that the programs behaviour can be determined by solely looking at the source code, and the program describes what the result should be and not how it is achieved.

Examples of non declarative constructs are I/O, threads, and mutable state.


### 2:

An environment `E` maps identifiers in a program to variables in the single-assignment store. A semantic statement is a pair `(S, E)`, where `S` is the statement to execute and `E` tells the abstract machine which store variable each identifier in `S` refers to.


### 3:

Thread, because it doesnt susped the thread its called in.

### 4:
1: Unrestricted
2: Regular
3: Sensitive
4: Free


### 5: 
aabc, acbc



### 6:
1: Empty statement
2: Statement sequence
3: Variable creation
4: Variable variable
5: Value
6: Conditional
7: Pattern matching
8: Procedure

### 7:


A list is a specific kind of record, and tuples are also a specific kind of record. A record has the format `label (field1: value field2: value)`, and lists have the record format `|(1: value 2: |(1: value, nil))`, where the label is "|", fieldnames are default 1 and 2 for the head and tail, and we have nested records ending with "nil". The list can be written with shorter syntax either `[a b]` or `a|b|nil` A tuple is a record where the feature keys are integers numbers such as `label(1: value 2: value)`, and can be written with shorter syntax `lable (value value)`.


### 8:

Success

### 9:
![[{2B0659AB-7897-4182-AC82-E50BBE9FB171}.png]]

### 10:

![[{06A117B9-258B-46E1-848C-1AC83A585026}.png]]

### 11:


Function A foldright and function B foldleft


### 12:

```
fun{Fact N}
	local Iterate in
		fun{Iterate N Partial}
			if N<2 then 
				Partial
			else
				{Iterate N-1 Partial*N}
			end
		end
		{Iterate N 1}
	end
end
```


### 13:


Introducing threads multiple instances of the single-assignment store

### 14:
Record

### 15:

```
numeral(0).
numeral(succ(X)) :- numeral(X).

greater_than(succ(X), Y).
greater_than (succ(X), succ(Y)) :- greather_than(X,Y).
greater_than (succ(X), Y) :- greather_than(X,Y).




```


## 2024

### 1:

Dataflow variables can be initiated to a unbound state, and then later bound to a value. Variables that are unbound can suspend statements that need them until bound. Dataflow variables are also immutable.


### 2: 


False: A declarative program must follow the functional paradigm.

### 3:

Unification is an operation on the single assignmentstore. The variable to value binding and variable to variable binding are two examples. On more complex data structures such as records, there can be partial values, and you can bind the unbounds variables in the record. Unification may cause unification failure.

### 4:

2 is regular.

4 is context free.

3 is context sensitive.

1 is unrestricted. 


### 5:

x and y and z


### 6:

![[{9784AB39-BFEC-40E5-9D5C-46F1263B540F}.png]]


### 7:

```
local Factorial in
	Factorial = proc {$ N Result}
		local Test in
			Test = N<2
			if Test then
				Result = 1
			else
				local Partial in
					local Nnext
						Nnext = N-1
						{Factorial Nnext Partial}
						Result = N*Partial
					end
				end
			end
		end
		
	end
end
```

### 8:

![[{E3A637BC-4342-4DBF-9139-CFC4CD869E1C}.png]]


### 9:

Computation halts


### 10:


![[{382A281C-2C69-4053-BB68-D7168CCCCB07}.png]]

### 11:

```
fun {Interleave List Item}
	{Foldright
	List
	nil
	fun{$ X} X end
	fun{$ Head Tail} 
	case Tail of nil then Head|Tail 
	else Head|Item|Tail end 
	end
	}
end
```

### 12:

![[{367D914C-EC83-4D18-950C-7873FE2AA115}.png]]


### 13:

In the producer: Computation is suspended when it tries to bind the ubound tail to a list of two unbound variables `Demand|Stream`.
In consumer: Binds the unbound variable to a pair of unbound variables, that creates the demand, and then uses the produced value from producer. It blocks because demand is unbound. 
The producer produces the value in parallel due to threads, and the consumer transforms the value. 


### 14:

```
listtran([], []).
listtran([H1|T1], [H2|T2]) :- tran(H1, H2), listtran(T1, T2).

```


### 15:
![[{8DDC7383-CC9C-4985-8919-FBB8902BC8B7}.png|422]]



## 2025

### 1:

Declarative variables mean that the variables first can be initiated to an unbound state, and when bound to a value, the cannot be unbound or bound to a different value / variable. Also, threads and other suspendable statementts can wait for an unbound value to be bound before completing. They are called declarative as to emphasize the fact they enable declarative programming, by holding the same value for the entire computation.


### 2:

Thread, as it wont halt the current threads computation.

### 3:

More than one parse tree.


### 4:

1: Unrestricted
2: Regular
3: Context sensisitve
4: Free

### 5:

( \[( if X >= Y then Z=X else Z=Y  ,  { Y->y, X->a, Z->c} ) ]  ,  {  lb = (proc {? X Y} if X>=Y then Z=X else Z=Y end end, {Y->y}), y=5 , a=3, c } )


### 6:
![[{DD480F18-158A-41AC-B4F2-9533A68C7F9F}.png|325]]


### 7:

![[{B6A69DC5-3D50-4100-B001-DA5DC6C30AC7}.png]]

### 8:

![[{CB771966-E177-4F13-9982-F987B1BFA3C2}.png]]

### 9:

```
proc {Fibonacci N ?Result} R1 R2 in
	if N == 0 then 0
	elseif N == 1 then 1
	else 
		{Fibonacci N-1 R1}
		{Fibonacci N-2 R2}
		Result = R1 + R2 
	end
end
```


### 10:
Function A is foldright and Function B is foldleft



### 11:

```
fun {Fib N}
	fun {Iterate I A B}
		if I==N then
			B
		else
			{Iterate I+1 B A+B}
		end
	end
in
	if N==0 then 0 else {Iterate 1 0 1} end
end
```

### 12:

```
fun {Filter List Criterion}
	{
	Foldright 
	List
	nil
	fun{$ X} X end
	fun{$ Item Rest}
	if {Criterion Item} then Item|Rest else Rest end end
	}

end
```



### 13:
![[{DCC30F87-6937-4CAF-AE0D-DD13D8BE6579}.png]]

### 14:

In the producer, computation is suspended when it tries try to bind the unbound tail to a pair of unbound variables (Demand|Stream as parameter of Iterate)
The consumer binds the unbound variable to a pair of unbound variables ("places the demand") and then wait for the value to be produced.
The producer produces the value and goes to the next iteration (in parallel, thanks to threads) / The consumer consumes/transforms the value and goes to the next iteration (in parallel, thanks to thread

### 15:

9
