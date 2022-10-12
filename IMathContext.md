# IMathContext Interface  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [IMathContext](IMathContext)  
  
**Derived:** [MathContext](MathContext)  
  
**References:** [MathContext](MathContext), [MathExpr](MathExpr), [MathExprExtensions](MathExprExtensions), [Precedence](Precedence)  
  
Contract for math context.  
  
```csharp  
public abstract interface IMathContext  
```  

## Properties  
  
### Parent  
  
The parent math context to inherit operators from.  
  
```csharp  
public virtual IMathContext Parent { get; set; }  
```  

**Property Value**  
  
[IMathContext](IMathContext)  
  
## Methods  
  
### EvaluateBinary(String, Double, Double)  
  
Evaluates a binary operation.  
  
```csharp  
public virtual double EvaluateBinary(string op, double a, double b);  
```  

**Parameters**  
  
`op` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
`a` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): Left value.  
  
`b` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): Right value.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result.  
  
### EvaluateUnary(String, Double)  
  
Evaluates an unary operation.  
  
```csharp  
public virtual double EvaluateUnary(string op, double a);  
```  

**Parameters**  
  
`op` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
`a` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The value.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result.  
  
### GetBinaryPrecedence(String)  
  
Returns the precedence of a binary operator. Unary operators have [Precedence.Prefix](Precedence#prefix) precedence.  
  
```csharp  
public virtual Precedence GetBinaryPrecedence(string operatorName);  
```  

**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
**Returns**  
  
[Precedence](Precedence): A [Precedence](Precedence) value.  
  
### IsBinary(String)  
  
Tells whether an operator is binary.  
  
```csharp  
public virtual bool IsBinary(string operatorName);  
```  

**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): True if the operator is binary, false if it does not exist or it is unary.  
  
### IsUnary(String)  
  
Tells whether an operator is unary.  
  
```csharp  
public virtual bool IsUnary(string operatorName);  
```  

**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): True if the operator is unary, false if it does not exist or it is binary.  
  
### RegisterBinary(String, Func<Double, Double, Double>, Precedence?)  
  
```csharp  
public virtual void RegisterBinary(string operatorName, Func<Double, Double, Double> operation, Precedence? precedence = null);  
```  

**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)  
  
`operation` [Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)  
  
`precedence` [Precedence?](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable)  
  
### RegisterUnary(String, Func<Double, Double>)  
  
```csharp  
public virtual void RegisterUnary(string operatorName, Func<Double, Double> operation);  
```  

**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)  
  
`operation` [Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)  
  