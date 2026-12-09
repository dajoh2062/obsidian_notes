
## 2025

### 1

Declarative variables mean that the variables first can be initiated to an unbound state, and when bound to a value, the cannot be unbound or bound to a different value / variable. Also, threads and other suspendable statementts can wait for an unbound value to be bound before completing. They are called declarative as to emphasize the fact they enable declarative programming, by holding the same value for the entire computation.


### 2
![[{E89ED62C-0733-4E7C-8EED-1678F7ADF228}.png]]

### 3

![[{25EA03A4-4796-40BF-86C8-4A8AEEAEF196}.png]]

### 4

1: Unrestricted

2: Regular

3: Context sensitive

4: Context free


### 5


( \[( if X >= Y then Z=X else Z=Y  ,  { Y->y, X->a, Z->c} ) ]  ,  {  lb = (proc {? X Y} if X>=Y then Z=X else Z=Y end end, {Y->y}), y=5 , a=3, c } )


### 6

![[{5627A2D1-8340-441E-BD61-C6A4607424A7}.png]]


### 7

![[{BEA24694-C5D8-44E1-AAEF-B53E3F184E77}.png]]

### 8
![[{B34AC569-3A10-47F1-B693-22CF1FAF3A9E}.png]]

### 9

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



### 10

A is fold right, B is Foldleft


### 11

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




### 12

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

### 13

![[{B531C8A8-F3FD-4355-87AB-22F802D5A4CD}.png]]
### 14

In the producer, computation is suspended when it tries try to bind the unbound tail to a pair of unbound variables (Demand|Stream as parameter of Iterate)
The consumer binds the unbound variable to a pair of unbound variables ("places the demand") and then wait for the value to be produced.
The producer produces the value and goes to the next iteration (in parallel, thanks to threads) / The consumer consumes/transforms the value and goes to the next iteration (in parallel, thanks to threads
### 15

9














## 2024

### 1

Data flow variables are variables that can be initiated to an unbound state, and then bound to a value. Once bound to a value, they cannot be changed. If unbound it can cause certain statements to susped until the a value has been bound.


### 2

False: A declarative program must follow the functional paradigm.


### 3

Unification is an operation on the single assignmentstore. The variable to value binding and variable to variable binding are two examples. On more complex data structures such as records, there can be partial values, and you can bind the unbounds variables in the record. Unification may cause unification failure.

### 4

2 is regular.

4 is context free.

3 is context sensitive.

1 is unrestricted. 


### 5
x and y and z

### 6

a pair , where is an environment


### 7

```

local Factorial in
   Factorial = proc {$ N Result}
      local Two in
         local Condition in
            Two = 2
            Condition = N < Two
            if Condition then
               Result = 1
            else
               local One in
                  local NMinusOne in
                     local RecursiveResult in
                        One = 1
                        NMinusOne = N - One
                        {Factorial NMinusOne RecursiveResult}
                        Result = N * RecursiveResult
                     end
                  end
               end
            end
         end
      end
   end
end
```

### 8

A way to store a procedure together with the values assigned to its parameters


### 9

Computation halts

### 10

![[{E71B2240-698E-4622-A185-712424751921}.png]]

### 11


```
fun {Interleave List Item}
	{FoldRight List nil
	 fun{$ N} N end
	 fun{$ X Y} case Y of nil then X|y else X|Item|Y end
	}
end
```




### 12

bar(baz)

### 13














## 2023


### 1 

A program is declarative if its output/result/behaviour can be determined solely by looking at the source code. Declarative programs always produce the same output because they are not influenced by unpredictable factors.
Constructs that are not declarative are I/O, threads, and mutable variables.


### 2

The environment contains the connected statements mapping between variables and identifiers in the single-assignment store. They are written as set of pairs such as {X -> x, Y -> y}, where x and y are stored in single assignement store, and X and Y are identifiers.


### 3 

thread

### 4

3: context sensitive

2: Regular grammar

4: Context free

1: Un restricted


### 5

aabc, acbc


### 6

1: Empty statement
2: Statement sequence
3: Variable creation
4: Variable variable
5: Value
6: Conditional
7: Pattern matching
8: Procedure




### 7

A list is a specific kind of record, and tuples are also a specific kind of record. A record has the format `label (field1: value field2: value)`, and lists have the record format `|(1: value 2: |(1: value, nil))`, where the label is "|", fieldnames are default 1 and 2 for the head and tail, and we have nested records ending with "nil". The list can be written with shorter syntax either `[a b]` or `a|b|nil` A tuple is a record where the feature keys are integers numbers such as `label(1: value 2: value)`, and can be written with shorter syntax `lable (value value)`.

### 8

Execution succeeds.

### 9

![[{7AF51075-CD05-4147-A7C9-C8828D0D30D8}.png]]

### 10

![[{E5A2F3B4-E14F-4DE3-9D46-0128B341AB91}.png]]

### 11


Function a is foldright, B is leftfold




### 12

```

fun {Fact N} 
	local Iterate in
		fun {Iterate N Partial}
			if N < 2
				Partial
			else
				{Iterate N-1 Partial*N}
			end
		end
		{Iterate N 1}
	end
end
```


### 13

Introducing threads requires multiple instances of the single-assignment store

### 14

Record


### 15

```prolog


numeral(0).
numeral(succ(X)) :- numeral(X).

greater_than(succ(X),X).
greater_than(succ(X), succ(Y)) :- greater_than(X, Y).
greater_than(succ(X), Y):- greater_than(X, Y).

```











## 2022



### 1

A declarative program must follow the functional paradigm

### 2

if without else


### 3 

```
proc {Fibonacci N ?Result}
   local R1 R2 in
      if N =< 2 then
         Result = 1
      else
         {Fibonacci N-1 R1}
         {Fibonacci N-2 R2}
         Result = R1 + R2
      end
   end
end
```



### 4

There is no next execution state (computation halts)

### 5

2 is regular
1 is unrestricted
3 is context sensitive
4 is context free

### 6

A ::=  B | A C A
B ::=  INT | B D B
C ::= "\*"
D ::= "+"
INT::= integers

### 7

Unification may push a new semantic statement to the stack

### 8

nested record with label = |, first field 1: something, second field a new record with |. Ending with second field being nil.

### 9

![[{DA2DF854-4F52-440A-BA5D-962FB7E455D4}.png]]

### 10

```

fun {Sum1 N}
	local Iterate Partial in
		fun {Iterate N Partial}
			if N==0 then
			Partial
			else
			{Iterate N-1 Partial+N}
		end
		{Iterate N 0}
	end
end

```


### 11

![[{40A28918-632A-4ABF-B957-2D3B8E3242C9}.png]]


### 12

![[{C31203B7-7947-4869-AD2B-FAA6692EA6A8}.png]]

### 13 

```
fun {Filter List Criterion}
	{Foldright 
	 List 
	 Nil 
	 fun{$ N} N end
	 fun{$ H Tail}
		 if {Criterion H} then
			H|Tail
		 else
			Tail	 
		 end
	end
	}
end
```


### 14

Introducing threads requires modifications to the abstract machine