# Readable format for response to Graeme's Email

The ADUG Email munged my response to Graeme email with detailed examples.  I thought it worth preserving so here is the email in the way I intended it.

--------------------------------------------------------------------------------------

On Behalf Of graeme.keast@
Sent: Sunday, 2 July 2017 5:50 PM
To: ADUG Members List
Subject: Re: [ADUG] Enumerated types - Helper records work for them too. PART 4


Hi Glen

I cannot understand what you are trying to achieve.

Are you trying to do the following?
```
type
    TMyType = (MyOptionA, MyOptionB, MyOptionC)

const
  TMyLabels  Array[TMyType] of string = ['Option A', 'Option B', 'Option C']; var
   MyType: TMyType;
Begin
MyType:= MyOptionB;
WriteLn('MyType ='+TMyLabels[MyType]);
end
```
Regards

Graeme

--------------------------------------------------------------------------------------

Hello Graeme,

No, your Example is precisely what we are wanting to avoid.  _**TLabelledEnum**_ It's is bit more powerful than that: it will implicitly handle all the conversions for you.

All you have to do to use it is, instead of _**TMyType**_, just use _**TLabelledEnum\<TMyType\>**_.

The thread has been running for a week or so now, and your example is where we were some time ago.  We wanted to move on from there to the next logical conclusion:  _**Can we encapsulate that in a generic type so we don’t have to explicitly write code to handle that example?**_  

If anyone hadn’t read the history, I see my last email might have seemed like mumbo-jumbo...apologies for that.

So, just to be clear, here are the scenarios that _TLabelledEnum_ solves (I'll try not to be too long winded here - I may fail...):
  1. Assign Values to an Enumerated Type using a string, integer OR Type Identifier
  2. Convert TO and From Integers, strings and Type identifiers implicitly - no round or square brackets required
  3. Add labels such as "My Option A" and use them to Assign OR output values - again automatically - no brackets required

That is what the _TLabelledEnum_ is all about.  Because it is a Generic Type, the importance of this is that you can now get _automatic type conversions on your existing conventional Enumerated type without writing any code_.

## Examples:

Assuming the Enumerated type in the original example
	 ```TMyType = (MyOptionA, MyOptionB, MyOptionC)```

--------------------------------------------------------------------------------------

Using TLabelledEnum generic type, you can now **assign a value using a string, integer or the original Type identifier**
```
Var MyLabelledType : TLabelledEnum<TMyType>; // <== this is all you need to do add support to existing types for all conversions
Begin
  //The following 3 lines of code all assign the MyLabelledType to TMyType.MyOptionA
  MyLabelledType := MyOptionA;
  MyLabelledType := 'option a';
  MyLabelledType := 0;	
End;
```
You can also Convert *To* and *From* integers and the  type identifier: eg
```
var 
  MyType : TMyType;
  MyLabelledType: TLabelledEnum<TMyType>;
Begin
  MyLabelledType := MyOptionB;  	// assign using Type Identifier
  MyLabelledType:= MyLabelledType +1;  	// increment from OptionB to OptionC
  MyType := MyLabelledType;  		// Assigns the value MyOptionC back to a TMyType
End;
```
**Implicitly use it as a string** for Output and **Assignment**
```
var MyLabelledType: TLabelledEnum<TMyType>;
Begin
  MyLabelledType := TMyType.MyOptionB;
  Writeln('The value of MyLabelled type is "'+MyLabelledType+'"); // returns ... "MyOptionB"
  MyLabelledType := 'myoptionC';
  Writeln('The value of MyLabelled type is "'+MyLabelledType+'"); // returns ... "MyOptionC"
End;
```
There is also a *Static Class Function "AsString"* to convert a type name (thats where the original discussion started).
```
var MyLabelledType: TLabelledEnum<TMyType>;
Begin
  Writeln('MyType.OptionA = "'+MyLabelledType.AsString(MyOptionA)+'"); // returns ... "MyOptionA"
  Writeln('MyType.OptionB = "'+MyLabelledType.AsString(MyOptionB)+'"); // returns ... "MyOptionB"
  Writeln('MyType.OptionC = "'+MyLabelledType.AsString(MyOptionC)+'"); // returns ... "MyOptionC"
  // note you can also use TLabelledNum<TMyType>.AsString(MyOptionC) - not very tidy though
End;
```
If you want to be clear about type safety, you can also use the ```.Enum``` property 
```
Var MyLabelledType : TLabelledEnum<TMyType>; 
Begin
  MyLabelledType.Enum := MyOptionA;
  Writeln('The value of MyLabelled type is "'+MyLabelledType+'"); // returns ... "MyOptionA"	
End;
```
You can also Alias your new type to prevent the angle brackets \<\> from distracting you - and you can pretty much forget that the _TMyType_ exists (if you want)
```
Type TMyLabelledType = TLabelledEnum<TMyType>; ...
Var 
  MyLabelledType : TMyLabelledType
Begin
...
End;
```
Lastly, which is really where it this was really leading, you can ALSO **ADD labels** which are accessible anywhere in your code:
```
// Assuming the labels 
Const TMyLabels  Array[TMyType] of string = ['Option A', 'Option B', 'Option C'];
Var		
	MyLabelledType1: TLabelledEnum<TMyType>;
 	MyLabelledType2: TLabelledEnum<TMyType>;
Begin
	MyLabelledType1.Labels := TMyLabels;  //  <== Assigns the labels to the TYPE (not just the variable)
	MyLabelledType1 := MyOptionC;
	Writeln('The value of MyLabelledType1 is "'+MyLabelledType1+'"'); // returns "Option C"
	// But also as assigning labels applies to the TYPE, not to the Variable, you can also do this:
	MyLabelledType2 := 'Option B';  // assigning by the LABEL to a DIFFERENT instance.
	MyLabelledType1 := 'MyOptionB'; // This ALSO still works 
End;
```
--------------------------------------------------------------------------------------
So now, Let's take your example again and update using _TLabelled_ Type you won't see a lot of difference because its only doing 1 thing but, Your Example:
```
type
  TMyType = (MyOptionA, MyOptionB, MyOptionC)
const
  TMyLabels  Array[TMyType] of string = ['Option A', 'Option B', 'Option C'];
var
  MyType: TMyType;
Begin
  MyType:= MyOptionB;
  WriteLn('MyType ='+TMyLabels[MyType]);
End;
```
Becomes:
```
type
  TMyType = (MyOptionA, MyOptionB, MyOptionC)
const
  TMyLabels  Array[TMyType] of string = ['Option A', 'Option B', 'Option C'];
var
  MyType: TLabelledEnum<TMyType>;
Begin
  MyOptions.Labels=TMyLabels;
  MyType:= MyOptionB; 
  WriteLn('MyType ='+MyType); // <== note that string is implicity converted
End;
```

This isn’t that great a saving, except that this is not a great example either.  A Better Example is Say in a Web post handler:
```
Using the conventional approach:
...
Var 
lOption: TMyType;
lOptionValue: String;
i: integer;
Begin
  lOptionValue := TWebRequest.QueryValue['MyOption']; // value is "Option b" received from HTTP Post
  for i := 0 to Pred(TMyLabels) do
    if sameText(TMyLabels[i],lOptionValue) then 
    Begin  
	lOption := TMyType(i);
	Break;
    End;
  // now we can use lOption as MyOptionB
  ...
End;
```
Using the _TLabelledEnum_ instead (assuming that you have assigned the label somewhere in the code - even in a different unit), this code becomes ...
```
Var 
lOption: TLabelledEnum<TMyType>;
Begin
  lOption := TWebRequest.QueryValue['MyOption'];   // value is "Option b";
  // now we can use lOption as MyOptionB
...
End;
```

I hope this clears it up.

Glen. 

