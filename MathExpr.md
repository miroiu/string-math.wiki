# MathExpr Class

**Namespace:** StringMath

**Assembly:** StringMath

**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [MathExpr](MathExpr)

**References:** [IMathContext](IMathContext), [MathExprExtensions](MathExprExtensions), [Precedence](Precedence)

A mathematical expression.

```csharp
public class MathExpr
```

## Constructors

### MathExpr(String)

Constructs a [MathExpr](MathExpr) from a string.

```csharp
public MathExpr(string text);
```

**Parameters**

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The math expression.

### MathExpr(String, IMathContext)

Constructs a [MathExpr](MathExpr) from an expression tree.

```csharp
public MathExpr(string text, IMathContext context);
```

**Parameters**

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`context` [IMathContext](IMathContext): The [IMathContext](IMathContext) in which this expression is evaluated.

## Properties

### Context

The [IMathContext](IMathContext) in which this expression is evaluated.

```csharp
public IMathContext Context { get; set; }
```

**Property Value**

[IMathContext](IMathContext)

### Item

```csharp
public double Item { get; set; }
```

**Property Value**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### LocalVariables

A collection of variable names excluding globals from [MathExpr.Variables](MathExpr#variables).

```csharp
public IReadOnlyCollection<String> LocalVariables { get; set; }
```

**Property Value**

[IReadOnlyCollection<String>](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection)

### Result

The result of the expression.

```csharp
public double Result { get; set; }
```

**Property Value**

[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### Text

Creates a string representation of the current expression.

```csharp
public string Text { get; set; }
```

**Property Value**

[String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

### Variables

A collection of variable names including globals extracted from the [MathExpr.Text](MathExpr#text).

```csharp
public IReadOnlyCollection<String> Variables { get; set; }
```

**Property Value**

[IReadOnlyCollection<String>](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection)

## Methods

### AddOperator(String, Func<Double, Double, Double>, Precedence?)

Add a new unary operator or overwrite an existing operator implementation. [Precedence](Precedence) is always [Precedence.Prefix](Precedence#prefix).

```csharp
public static void AddOperator(string name, Func<Double, Double, Double> operation, Precedence? precedence = null);
```

**Parameters**

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator's string representation.

`operation` [Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The operation to execute for this operator.

`precedence` [Precedence?](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable)

### AddOperator(String, Func<Double, Double>)

```csharp
public static void AddOperator(string name, Func<Double, Double> operation);
```

**Parameters**

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`operation` [Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

### AddVariable(String, Double)

```csharp
public static void AddVariable(string name, double value);
```

**Parameters**

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)

### Compile()

Compiles a [MathExpr](MathExpr) into a delegate.

```csharp
public Func<Double> Compile();
```

**Returns**

[Func<Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): A type safe delegate.

### Compile(String)

```csharp
public Func<Double, Double> Compile(string var);
```

**Parameters**

`var` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

### Compile(String, String)

```csharp
public Func<Double, Double, Double> Compile(string var1, string var2);
```

**Parameters**

`var1` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var2` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

### Compile(String, String, String)

```csharp
public Func<Double, Double, Double, Double> Compile(string var1, string var2, string var3);
```

**Parameters**

`var1` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var2` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var3` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Func<Double, Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

### Compile(String, String, String, String)

```csharp
public Func<Double, Double, Double, Double, Double> Compile(string var1, string var2, string var3, string var4);
```

**Parameters**

`var1` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var2` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var3` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var4` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Func<Double, Double, Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

### Compile(String, String, String, String, String)

```csharp
public Func<Double, Double, Double, Double, Double, Double> Compile(string var1, string var2, string var3, string var4, string var5);
```

**Parameters**

`var1` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var2` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var3` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var4` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`var5` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

**Returns**

[Func<Double, Double, Double, Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

### SetOperator(String, Func<Double, Double, Double>, Precedence?)

Add a new unary operator or overwrite an existing operator implementation. [Precedence](Precedence) is always [Precedence.Prefix](Precedence#prefix).

```csharp
public MathExpr SetOperator(string name, Func<Double, Double, Double> operation, Precedence? precedence = null);
```

**Parameters**

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The operator's string representation.

`operation` [Func<Double, Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func): The operation to execute for this operator.

`precedence` [Precedence?](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable)

**Returns**

[MathExpr](MathExpr): The current math expression.

### SetOperator(String, Func<Double, Double>)

```csharp
public MathExpr SetOperator(string name, Func<Double, Double> operation);
```

**Parameters**

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String)

`operation` [Func<Double, Double>](https://docs.microsoft.com/en-us/dotnet/api/System.Func)

**Returns**

[MathExpr](MathExpr)

### Substitute(String, Double)

Substitutes the variable with the given value.

```csharp
public MathExpr Substitute(string name, double value);
```

**Parameters**

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/System.String): The name of the variable.

`value` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): The new value.

**Returns**

[MathExpr](MathExpr)

### ToString()

```csharp
public override string ToString();
```

**Returns**

[String](https://docs.microsoft.com/en-us/dotnet/api/System.String)
