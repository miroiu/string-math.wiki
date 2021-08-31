# VariablesCollection Class  
  
**Namespace:** StringMath  
  
**Assembly:** StringMath  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [Dictionary<String, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary) → [VariablesCollection](VariablesCollection)  
  
**Implements:** [IVariablesCollection](IVariablesCollection)  
  
**Derived:** [Calculator](Calculator)  
  
**References:** [IVariablesCollection](IVariablesCollection), [SMath](SMath)  
 
A collection of variables.

```csharp  
public class VariablesCollection : Dictionary<string, double>, IVariablesCollection  
```  
## Constructors  
  
### VariablesCollection()  
  
```csharp  
public VariablesCollection();  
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
public void CopyTo(IVariablesCollection other);  
```  
**Parameters**  
  
`other` [IVariablesCollection](IVariablesCollection): The other collection.  
  
### SetValue(String, Double)  
  
Overwrites the value of a variable.  
  
```csharp  
public void SetValue(string name, double value);  
```  
**Parameters**  
  
`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The variable's name.  
  
`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The new value.
  
### TryGetValue(String, out Double)  
  
Gets the value of the variable.  
  
```csharp  
public bool TryGetValue(string name, out double value);  
```  
**Parameters**  
  
`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The variable's name.  
  
`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The value of the variable.  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean): true if the variable exists, false otherwise.  
  

