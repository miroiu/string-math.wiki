# OperationInfo Class  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [OperationInfo](OperationInfo)  
  
**References:** [SMath](SMath), [Calculator](Calculator), [ICalculator](ICalculator)  
  
An optimized and cached math expression.  
  
```csharp  
public sealed class OperationInfo  
```  
## Properties  
  
### Expression  
  
The math expression that was used to create this operation.  
  
```csharp  
public string Expression { get; }  
```  
**Property Value**  
  
[String](https://docs.microsoft.com/en-us/dotnet/api/System.String)  
  
### Variables  
  
A collection of variable names extracted from the [OperationInfo.Expression](OperationInfo#expression).  
  
```csharp  
public IReadOnlyCollection<string> Variables { get; }  
```  
**Property Value**  
  
[IReadOnlyCollection&lt;string&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection)  
  
