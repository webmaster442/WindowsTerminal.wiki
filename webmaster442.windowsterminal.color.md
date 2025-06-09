[`< Back`](./)

---

# Color

Namespace: Webmaster442.WindowsTerminal

Represents a color in RGB format.

```csharp
public struct Color
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Color](./webmaster442.windowsterminal.color.md)<br>
Implements [IParsable&lt;Color&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iparsable-1), [IEquatable&lt;Color&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute)

## Properties

### **R**

Gets the Red component.

```csharp
public byte R { get; }
```

#### Property Value

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **G**

Gets the Green component.

```csharp
public byte G { get; }
```

#### Property Value

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

### **B**

Gets the Blue component.

```csharp
public byte B { get; }
```

#### Property Value

[Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

## Constructors

### **Color(Byte, Byte, Byte)**

Initializes a new instance of the [Color](./webmaster442.windowsterminal.color.md) struct with the specified RGB values.

```csharp
Color(byte r, byte g, byte b)
```

#### Parameters

`r` [Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The red component.

`g` [Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The green component.

`b` [Byte](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The blue component.

## Methods

### **Parse(String, IFormatProvider)**

Parse a color from a string representation.

```csharp
Color Parse(string s, IFormatProvider provider)
```

#### Parameters

`s` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string representation. Supported formats are: Supported are: rgb(r, g, b), ##rrggbb and hsl(h, s%, l%)

`provider` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>
format provider

#### Returns

[Color](./webmaster442.windowsterminal.color.md)<br>
A color in RGB space

#### Exceptions

[FormatException](https://docs.microsoft.com/en-us/dotnet/api/system.formatexception)<br>
Invalid format was specified

### **TryParse(String, IFormatProvider, Color&)**

Try to Parse a color from a string representation.

```csharp
bool TryParse(string s, IFormatProvider provider, Color& result)
```

#### Parameters

`s` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
string representation. Supported formats are: Supported are: rgb(r, g, b), ##rrggbb and hsl(h, s%, l%)

`provider` [IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iformatprovider)<br>
format provider

`result` [Color&](./webmaster442.windowsterminal.color&.md)<br>
A color in RGB space

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true, if parsing was successfull, otherwise false

### **FromHsl(Double, Double, Double)**

Create a color from its HSL representation.

```csharp
Color FromHsl(double hue, double saturation, double light)
```

#### Parameters

`hue` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
Color Hue

`saturation` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
Color saturation

`light` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
Color light

#### Returns

[Color](./webmaster442.windowsterminal.color.md)<br>
A color in RGB space

### **ToString()**

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **GetHashCode()**

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Equals(Object)**

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(Color)**

```csharp
bool Equals(Color other)
```

#### Parameters

`other` [Color](./webmaster442.windowsterminal.color.md)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
