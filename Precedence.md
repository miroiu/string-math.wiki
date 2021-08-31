# Precedence Struct  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/System.ValueType) → [Precedence](Precedence)  
  
**Implements:** [IEquatable&lt;Precedence&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable)  
  
**References:** [IMathContext](IMathContext), [ICalculator](ICalculator)  
  
The operator precedence.  
  
```csharp  
public readonly struct Precedence : IEquatable<Precedence>  
```  
## Fields  
  
### None  
  
The lowest precedence value.  
  
```csharp  
public static Precedence None;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
### Addition  
  
Addition precedence (0).  
  
```csharp  
public static Precedence Addition;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
### Multiplication  
  
Multiplication precedence (1).  
  
```csharp  
public static Precedence Multiplication;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
### Power  
  
Power precedence (2).  
  
```csharp  
public static Precedence Power;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
### Logarithmic  
  
Logarithmic precedence (3).  
  
```csharp  
public static Precedence Logarithmic;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
### UserDefined  
  
User-defined precedence (4).  
  
```csharp  
public static Precedence UserDefined;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
### Prefix  
  
The highest precedence value.  
  
```csharp  
public static Precedence Prefix;  
```  
**Field Value**  
  
[Precedence](Precedence)  
  
## Methods  
  
### Equals(Precedence)  

Indicates whether the current object is equal to another object of the same type.

```csharp  
public bool Equals(Precedence other);  
```  
**Parameters**  
  
`other` [Precedence](Precedence): An object to compare with this object.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): true if the current object is equal to the other parameter; otherwise, false.  
  
### Equals(Object)  
  
Indicates whether this instance and a specified object are equal.

```csharp  
public override bool Equals(object obj);  
```  
**Parameters**  
  
`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object): The object to compare with the current instance.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): true if obj and this instance are the same type and represent the same value; otherwise, false. 
  
### GetHashCode()  

Returns the hash code for this instance.
  
```csharp  
public override int GetHashCode();  
```  
**Returns**  
  
[Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32): A 32-bit signed integer that is the hash code for this instance.  
  
