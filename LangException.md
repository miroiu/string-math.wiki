# LangException Class  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception) → [LangException](LangException)  
  
**References:** [ErrorCode](ErrorCode)  
  
Base library exception.  
  
```csharp  
public sealed class LangException : Exception  
```  
## Properties  
  
### ErrorType  
  
The error code of the exception.  
  
```csharp  
public ErrorCode ErrorType { get; }  
```  
**Property Value**  
  
[ErrorCode](ErrorCode)  
  
### Position  
  
The position of the token where the exception was raised.  
  
```csharp  
public int Position { get; }  
```  
**Property Value**  
  
[Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)  
  
