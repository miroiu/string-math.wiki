# IMathContext Interface  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [IMathContext](IMathContext)  
  
**References:** [Calculator](Calculator), [Precedence](Precedence)  
  
Contract for a math context.  
  
```csharp  
public interface IMathContext  
```  
## Methods  
  
### EvaluateBinary(String, Double, Double)  
  
Evaluates a binary operation.  
  
```csharp  
double EvaluateBinary(string op, double a, double b);  
```  
**Parameters**  
  
`op` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
`a` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): Left value.  
  
`b` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): Right value.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result.  
  
### EvaluateUnary(String, Double)  
  
Evaluates a unary operation.  
  
```csharp  
double EvaluateUnary(string op, double a);  
```  
**Parameters**  
  
`op` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
`a` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The value.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result.  
  
### GetBinaryPrecedence(String)  
  
Returns the precedence of a binary operator. Unary operators have [Precedence.Prefix](Precedence#prefix) precedence.  
  
```csharp  
Precedence GetBinaryPrecedence(string operatorName);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
**Returns**  
  
[Precedence](Precedence): A [Precedence](Precedence) value.  
  
### IsBinary(String)  
  
Tells whether an operator is binary.  
  
```csharp  
bool IsBinary(string operatorName);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): True if the operator is binary, false if it does not exist or it is unary.  
  
### IsUnary(String)  
  
Tells whether an operator is unary.  
  
```csharp  
bool IsUnary(string operatorName);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): True if the operator is unary, false if it does not exist or it is binary.  
  
### RegisterBinary(String, Func<Double, Double, Double>, Precedence?)  
 
Registers a binary operator implementation.

```csharp  
void RegisterBinary(string operatorName, Func<double, double, double> operation, Precedence? precedence = null);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The name of the operator.  
  
`operation` [Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The implementation of the operator.  
  
`precedence` [Precedence](Precedence): The precedence of the operator.  
  
### RegisterUnary(String, Func<Double, Double>)  
  
Registers a unary operator implementation. Precedence is [Precedence.Prefix](Precedence#prefix).

```csharp  
void RegisterUnary(string operatorName, Func<double, double> operation);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The name of the operator.  
  
`operation` [Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The implementation of the operator.  
  
