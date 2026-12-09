

Genercity:

```
fun {Applytwice Function X}
	{Function {Function X}}
end

% {ApplyTwice fun {$ X} X+1 end 5}  =>  7
```

Embedding:

```
fun {ApplyAll Functions X}
   case Functions
   of nil then nil
   [] F|Rest then {F X}|{ApplyAll Rest X}
   end
end
% {ApplyAll [fun {$ X} X+1 end fun {$ X} X*2 end] 5}  =>  [6 10]
```


Instantiation:

```
fun {MakeAdder N}
   fun {$ X} X+N end
end
% {{MakeAdder 10} 3}  =>  13
```


Producer:

```
% Producer
fun {Enumerate From To}
   if From>To then nil
   else From|{Enumerate From+1 To}
   end
end
% {Enumerate 1 3}  =>  [1 2 3]
```


Transducer:

```
fun {DoubleAll Xs}
   {Map Xs fun {$ X} X*2 end}
end
% {DoubleAll [1 2 3]}  =>  [2 4 6]
```


Map (transducer):

```
fun {Map Xs F}
   case Xs
   of nil then nil
   [] H|T then {F H}|{Map T F}
   end
end
% {Map [1 2 3] fun {$ X} X+10 end}  =>  [11 12 13]

```

Filter (Transducer):

```

fun {Filter Xs Keep}
   case Xs
   of nil then nil
   [] H|T then
      if {Keep H} then H|{Filter T Keep}
      else {Filter T Keep}
      end
   end
end
% {Filter [1 2 3] fun {$ X} X>1 end}  =>  [2 3]
```


Foldright:

```
fun {FoldRight Xs Base Transform Combine}
   case Xs
   of nil then Base
   [] H|T then
      {Combine {Transform H} {FoldRight T Base Transform Combine}}
   end
end
```

Foldleft:

```
fun {FoldLeft Xs Acc Transform Combine}
   case Xs
   of nil then Acc
   [] H|T then
      {FoldLeft T {Combine Acc {Transform H}} Transform Combine}
   end
end
```

Usage:

```
fun {Id X} X end
fun {Minus X Y} X-Y end

% {FoldRight [1 2 3] 0 Id Minus}  =>   2
% {FoldLeft  [1 2 3] 0 Id Minus}  =>  ~6
```


Zip:

```
fun {Zip Xs Ys}
   case Xs#Ys
   of (X|Xr)#(Y|Yr) then (X#Y)|{Zip Xr Yr}
   else nil
   end
end
% {Zip [1 2] [a b]}  =>  [1#a 2#b]

```

Mux:

```
fun {Mux Rows Combine}
   case Rows
   of nil then nil
   [] nil|_ then nil
   else
      Heads = {Map Rows fun {$ H|_} H end}
      Tails = {Map Rows fun {$ _|T} T end}
   in
      {Combine Heads}|{Mux Tails Combine}
   end
end
% {Mux [[1 2] [10 20] [100 200]] Sum}  =>  [111 222]

```


Difference list:

```
fun {AddLast Start#Tail X}
   NewTail
in
   Tail = X|NewTail
   Start#NewTail
end

local Start Tail NewTail in
   Start = 1|2|Tail
   Start#NewTail = {AddLast Start#Tail 3}
   NewTail = nil
   {Browse Start}  % [1 2 3]
end
```


Streams:
```
fun {StreamEnumerate From To}
   thread {Enumerate From To} end
end

fun {StreamMap Input F}
   thread {Map Input F} end
end

fun {StreamPipeline From To}
   Input = {StreamEnumerate From To}
   Doubled = {StreamMap Input fun {$ X} X*2 end}
in
   thread {Sum Doubled} end
end
% {StreamPipeline 1 3}  =>  eventually 12
```


Demand-driven stream and DemandMap:

```
declare

proc {DemandEnumerate Start Next Transform Stream}
   proc {Iterate Index Demand|Stream}
      Demand = {Transform Index}
      {Iterate {Next Index} Stream}
   end
in
   thread {Iterate Start Stream} end
end



fun {DemandMap Stream Function}
   fun {Iterate Stream}
      Demand|Rest = Stream
      Result = {Function Demand}
   in
      Result|{Iterate Rest}
   end
in
   thread {Iterate Stream} end
end



local Input Output in
   {DemandEnumerate 1
      fun {$ N} N+1 end
      fun {$ N} N end
      Input}

   Output = {DemandMap Input fun {$ N} N*10 end}
   {Browse {List.take Output 3}}  % [10 20 30]
end

```


Lazy evaluation:

```

fun lazy {LazyFrom N}
   N|{LazyFrom N+1}
end

% {List.take {LazyFrom 1} 3}  =>  [1 2 3]

```

Lazy without lazy keyword:

```
declare LazyNumberGenerator X
fun {LazyNumberGenerator StartValue} LazyNumber in
	fun {LazyNumber}
		{LazyNumberGenerator StartValue+1}
	end


	num(StartValue LazyNumber)
end


X = {{{{LazyNumberGenerator 0}.2}.2}.2}
```














### ChatGPT exercises:


Genercity:

```
fun {CombineThree A B C Function}
	{Function {Function A B} C}
end
```



Embedding:

```
fun {ApplyTwo Functions Value}
	case Functions of nil then 
		nil
	[] H|T then
		{H Value}| {ApplyTwo T Value}
	end
end
```


Instantiation:

```
fun {MakeMultiplier Factor}
	fun{$ X} Factor * X end
end
```

Map:

```
fun {MyMap Xs F}
   case Xs
   of nil then nil
   [] H|T then {F H}|{MyMap T F}
   end
end
```


Foldright:

```
fun{Foldright List Null Transform Combine}
	case List of nil then Null
	[] H|T then 
		{Combine {Transform H} {Foldright T Null Transform Combine}}
	end

end
```


Foldleft:

```
fun {Foldleft List Acc Transform Combine}
   case List
   of nil then Acc
   [] H|T then
      {Foldleft T {Combine Acc {Transform H}} Transform Combine}
   end
end
```



Producer:

```
fun {ByTwos Start Stop}
   if Stop < Start then nil
   else Start|{ByTwos Start+2 Stop}
   end
end
```

Transducer:

```
fun {DuplicateEach List}
   case List
   of nil then nil
   [] H|T then H|H|{DuplicateEach T}
   end
end
```

Consumer: 

```
fun {SumSquares List}
   fun {Iterate Xs Partial}
      case Xs
      of nil then Partial
      [] H|T then
         Squared = H*H
      in
         {Iterate T Partial+Squared}
      end
   end
in
   {Iterate List 0}
end
```

Stream:

```
fun{StreamByTwos Start Stop}
	thread {ByTwos Start Stop} end

end
```

Pipeline:

```
fun {Pipeline Start Stop}
   Input = {StreamByTwos Start Stop}
   Mapped = thread {MyMap Input fun {$ X} X+1 end} end
in
   thread {SumSquares Mapped} end
end

{Browse {Pipeline 2 6}}  % eventually 83
```


Demand-driven streams:

```
proc {DemandCount Start Stream}
   proc {Fill N Head|Tail}
      Head = N
      {Fill N+1 Tail}
   end
in
   thread {Fill Start Stream} end
en
```


Demand map:

```
fun {MyDemandMap Input F}
   fun {Iterate Stream}
      Head|Tail = Stream
      Result = {F Head}
   in
      Result|{Iterate Tail}
   end
in
   thread {Iterate Input} end
end

local S Mapped in
   {DemandCount 5 S}
   Mapped = {MyDemandMap S fun {$ N} N*10 end}
   {Browse {List.take Mapped 3}}  % [50 60 70]
end
```


Lazy:

```
fun lazy {LazyCount N}
   N|{LazyCount N+1}
end

local S in
   S = {LazyCount 5}
   {Browse {List.take S 3}}  % [5 6 7]
end
```

