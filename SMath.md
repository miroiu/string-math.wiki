# SMath Class  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [SMath](SMath)  
  
**References:** [OperationInfo](OperationInfo), [VariablesCollection](VariablesCollection)  
  
Calculator static API.  
  
```csharp  
public static class SMath  
```  
## Methods  
  
### AddOperator(String, Func<Double, Double, Double>, Precedence?)  
  
Add a new binary operator or overwrite an existing operator implementation.
  
```csharp  
public void AddOperator(string operatorName, Func<double, double, double> operation, Precedence? precedence = null);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator's string representation.  
  
`operation` [Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The operation to execute for this operator.  
  
`precedence` [Precedence?](Precedence): [Precedence.UserDefined](Precedence#userdefined) precedence by default.
  
### AddOperator(String, Func<Double, Double>)  
  
Add a new unary operator or overwrite an existing operator implementation. [Precedence](Precedence) is always [Precedence.Prefix](Precedence#prefix).  

```csharp  
public void AddOperator(string operatorName, Func<double, double> operation);  
```  
**Parameters**  
  
`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator's string representation.  
  
`operation` [Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The operation to execute for this operator.  
  
### CreateOperation(String)  
  
Creates an operation that can be evaluated later.  
  
```csharp  
public OperationInfo CreateOperation(string expression);  
```  
**Parameters**  
  
`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression to evaluate.  
  
**Returns**  
  
[OperationInfo](OperationInfo): The new operation.  
  
### Evaluate(String)  
  
Evaluates a math expression that can contain variables and returns a double. 
  
```csharp  
public double Evaluate(string expression);  
```  
**Parameters**  
  
`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression to evaluate.  
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result as a double value.  
  
### Evaluate(OperationInfo)  
  
Evaluates a cached mathematical expression.  
  
```csharp  
public double Evaluate(OperationInfo operation);  
```  
**Parameters**  
  
`operation` [OperationInfo](OperationInfo): The math expression to evaluate.    
  
**Returns**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result as a double value.  
  
### SetValue(String, Double)  
  
Overwrites the value of a variable.  
  
```csharp  
public void SetValue(string name, double value);  
```  
**Parameters**  
  
`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The variable's name.  
  
`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The new value.

### SetValues(VariablesCollection)  
  
Add a collection of variables.  
  
```csharp  
public static void SetValues(VariablesCollection variables);  
```  
**Parameters**  
  
`variables` [VariablesCollection](VariablesCollection): The variables to be set with their values.  
  
