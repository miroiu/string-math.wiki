# MathExprExtensions Class

**Namespace:** StringMath

**Assembly:** StringMath

**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [MathExprExtensions](MathExprExtensions)

**References:** [MathExpr](MathExpr), [IMathContext](IMathContext)

Extensions for [MathExpr](MathExpr).

```csharp
public static class MathExprExtensions
```

## Methods

### Eval(String)

```csharp
public static double Eval(string value);
```

**Parameters**

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### Eval(String, IMathContext)

```csharp
public static double Eval(string value, IMathContext context);
```

**Parameters**

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`context` [IMathContext](IMathContext)

**Returns**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### Substitute(String, String, Double)

```csharp
public static MathExpr Substitute(string expr, string var, double val);
```

**Parameters**

`expr` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`val` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

**Returns**

[MathExpr](MathExpr)

### ToMathExpr(String)

```csharp
public static MathExpr ToMathExpr(string expr);
```

**Parameters**

`expr` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[MathExpr](MathExpr)

### ToMathExpr(String, IMathContext)

```csharp
public static MathExpr ToMathExpr(string expr, IMathContext context);
```

**Parameters**

`expr` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`context` [IMathContext](IMathContext)

**Returns**

[MathExpr](MathExpr)
