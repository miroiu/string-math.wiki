
# ICalculator Interface  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [ICalculator](ICalculator)  
  
**Implements:** [IVariablesCollection](IVariablesCollection)  
  
**Derived:** [Calculator](Calculator)  
  
**References:** [OperationInfo](OperationInfo), [Precedence](Precedence)  
  
A calculator.  
  
```csharp  
public interface ICalculator : IVariablesCollection  
```  
## Methods  
  
### AddOperator(String, Func<Double, Double, Double>, Precedence?)  
  
Add a new binary operator or overwrite an existing operator implementation.
  
```csharp  
public virtual void AddOperator(string operatorName, Func<Double, Double, Double> operation, Precedence? precedence = null);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator's string representation.  
  
`operation` [Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The operation to execute for this operator.  
  
`precedence` [Precedence?](Precedence): [Precedence.UserDefined](Precedence#userdefined) precedence by default.
  
### AddOperator(String, Func<Double, Double>)  
  
Add a new unary operator or overwrite an existing operator implementation. [Precedence](Precedence) is always [Precedence.Prefix](Precedence#prefix).  

```csharp  
public virtual void AddOperator(string operatorName, Func<Double, Double> operation);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator's string representation.  
  
`operation` [Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The operation to execute for this operator.  
  
### CreateOperation(String)  
  
Creates an operation that can be evaluated later.  
  
```csharp  
public virtual OperationInfo CreateOperation(string expression);  
```  
**Parameters**  
  
`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression to evaluate.  
  
**Returns**  
  
[OperationInfo](OperationInfo): The new operation.  
  
### Evaluate(OperationInfo)  
  
Evaluates a cached mathematical expression.  
  
```csharp  
public virtual double Evaluate(OperationInfo operation);  
```  
**Parameters**  
  
`operation` [OperationInfo](OperationInfo): The math expression to evaluate.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result as a double value.  
  
### Evaluate(String)  
  
Evaluates a math expression which can contain variables and returns a double.  
  
```csharp  
public virtual double Evaluate(string expression);  
```  
**Parameters**  
  
`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression to evaluate.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result as a double.  
  
