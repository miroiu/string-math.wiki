# MathException Class

**Namespace:** StringMath

**Assembly:** StringMath

**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception) → [MathException](MathException)

**References:** [ErrorCode](ErrorCode)

Base library exception.

```csharp
public sealed class MathException : Exception
```

## Properties

### Code

The error code of the exception.

```csharp
public ErrorCode Code { get; set; }
```

**Property Value**

[ErrorCode](ErrorCode)

### Position

The position of the token where the exception was raised.

```csharp
public int Position { get; set; }
```

**Property Value**

[Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)
