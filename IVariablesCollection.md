# IVariablesCollection Interface  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [IVariablesCollection](IVariablesCollection)  
  
**Implements:** [IEnumerable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable)  
  
**Derived:** [ICalculator](ICalculator), [VariablesCollection](VariablesCollection)  
  
**References:** [Calculator](Calculator), [VariablesCollection](VariablesCollection)  
  
A collection of variables.  
  
```csharp  
public interface IVariablesCollection : IEnumerable<String>  
```  
## Properties  
  
### Indexer

Overwrites the value of a variable.
  
```csharp  
public double this[string name] { set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The new value.  

## Methods  
  
### CopyTo(IVariablesCollection)  
  
Copies the variables to another collection.  
  
```csharp  
void CopyTo(IVariablesCollection other);  
```  
**Parameters**  
  
`other` [IVariablesCollection](IVariablesCollection): The other collection.  
  
### SetValue(String, Double)  
  
Overwrites the value of a variable.  
  
```csharp  
void SetValue(string name, double value);  
```  
**Parameters**  
  
`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The variable's name.  
  
`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The new value.  
  
### TryGetValue(String, out Double)  
  
Gets the value of the variable.  
  
```csharp  
bool TryGetValue(string name, out double value);  
```  
**Parameters**  
  
`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The variable's name.  
  
`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The value of the variable.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): true if the variable exists, false otherwise.  
  
