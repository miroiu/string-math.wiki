# MathContext Class

**Namespace:** StringMath

**Assembly:** StringMath

**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [MathContext](MathContext)

**Implements:** [IMathContext](IMathContext)

**References:** [IMathContext](IMathContext), [Precedence](Precedence)

```csharp
public sealed class MathContext : IMathContext
```

## Constructors

### MathContext(IMathContext)

Creates a new instance of a MathContext.

```csharp
public MathContext(IMathContext parent);
```

**Parameters**

`parent` [IMathContext](IMathContext): The parent context to inherit operators from.

### MathContext()

Creates a new instance of a MathContext.

```csharp
public MathContext();
```

## Fields

### Default

The global instance used by StringMath.MathExpr.AddOperator(System.String,System.Func{System.Double,System.Double}) methods.

```csharp
public static IMathContext Default;
```

**Field Value**

[IMathContext](IMathContext)

## Properties

### Parent

The parent context to inherit from.

```csharp
public virtual IMathContext Parent { get; set; }
```

**Property Value**

[IMathContext](IMathContext)

## Methods

### EvaluateBinary(String, Double, Double)

```csharp
public virtual double EvaluateBinary(string op, double a, double b);
```

**Parameters**

`op` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`a` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

`b` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

**Returns**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### EvaluateUnary(String, Double)

```csharp
public virtual double EvaluateUnary(string op, double a);
```

**Parameters**

`op` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`a` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

**Returns**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### GetBinaryPrecedence(String)

```csharp
public virtual Precedence GetBinaryPrecedence(string operatorName);
```

**Parameters**

`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Precedence](Precedence)

### IsBinary(String)

```csharp
public virtual bool IsBinary(string operatorName);
```

**Parameters**

`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)

### IsUnary(String)

```csharp
public virtual bool IsUnary(string operatorName);
```

**Parameters**

`operatorName` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)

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
