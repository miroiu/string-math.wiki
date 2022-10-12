# Precedence Struct

**Namespace:** StringMath

**Assembly:** StringMath

**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/System.ValueType) → [Precedence](Precedence)

**Implements:** [IEquatable<Precedence>](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable)

**References:** [MathContext](MathContext), [IMathContext](IMathContext), [MathExpr](MathExpr)

The operator precedence.

```csharp
public struct Precedence : ValueType, IEquatable<Precedence>
```

## Fields

### Addition

Addition precedence (0).

```csharp
public static Precedence Addition;
```

**Field Value**

[Precedence](Precedence)

### Logarithmic

Logarithmic precedence (16).

```csharp
public static Precedence Logarithmic;
```

**Field Value**

[Precedence](Precedence)

### Multiplication

Multiplication precedence (4).

```csharp
public static Precedence Multiplication;
```

**Field Value**

[Precedence](Precedence)

### None

The lowest precedence value.

```csharp
public static Precedence None;
```

**Field Value**

[Precedence](Precedence)

### Power

Power precedence (8).

```csharp
public static Precedence Power;
```

**Field Value**

[Precedence](Precedence)

### Prefix

The highest precedence value.

```csharp
public static Precedence Prefix;
```

**Field Value**

[Precedence](Precedence)

### UserDefined

User defined precedence (32).

```csharp
public static Precedence UserDefined;
```

**Field Value**

[Precedence](Precedence)

## Methods

### Equals(Precedence)

```csharp
public virtual bool Equals(Precedence other);
```

**Parameters**

`other` [Precedence](Precedence)

**Returns**

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)

### Equals(Object)

```csharp
public override bool Equals(object obj);
```

**Parameters**

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object)

**Returns**

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)

### GetHashCode()

```csharp
public override int GetHashCode();
```

**Returns**

[Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)
