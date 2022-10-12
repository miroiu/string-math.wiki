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

Evaluates a math expression from a string in a given context.

```csharp
public static double Eval(string value);
```

**Parameters**

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression.

**Returns**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The result as a double.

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

Converts a string to a [MathExpr](MathExpr) and substitutes the given variable.

```csharp
public static MathExpr Substitute(string expr, string var, double val);
```

**Parameters**

`expr` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression.

`var` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The variable's name.

`val` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The variable's value.

**Returns**

[MathExpr](MathExpr): A [MathExpr](MathExpr).

### ToMathExpr(String)

Converts a string expression to a [MathExpr](MathExpr).

```csharp
public static MathExpr ToMathExpr(string expr);
```

**Parameters**

`expr` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The string to convert.

**Returns**

[MathExpr](MathExpr): A [MathExpr](MathExpr).

### ToMathExpr(String, IMathContext)

```csharp
public static MathExpr ToMathExpr(string expr, IMathContext context);
```

**Parameters**

`expr` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`context` [IMathContext](IMathContext)

**Returns**

[MathExpr](MathExpr)
