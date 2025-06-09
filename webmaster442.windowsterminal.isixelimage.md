[`< Back`](./)

---

# ISixelImage

Namespace: Webmaster442.WindowsTerminal

Represents an RGB image that can be encoded into Sixel format.

```csharp
public interface ISixelImage
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **Width**

Image width

```csharp
public abstract int Width { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Height**

Image height

```csharp
public abstract int Height { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Methods

### **GetColor(Int32, Int32)**

Image pixel color at the specified coordinates.

```csharp
Color GetColor(int x, int y)
```

#### Parameters

`x` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Horizonatl coordinate

`y` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Vertical coordinate

#### Returns

[Color](./webmaster442.windowsterminal.color.md)<br>
Color at given position

### **FromStream(Stream, Nullable&lt;SixelOptions&gt;)**

Create an ISixelImage from a stream.

```csharp
ISixelImage FromStream(Stream stream, Nullable<SixelOptions> sixelOptions)
```

#### Parameters

`stream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>
Image stream data

`sixelOptions` [Nullable&lt;SixelOptions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Sixel conversion options

#### Returns

[ISixelImage](./webmaster442.windowsterminal.isixelimage.md)<br>
An ISixelImage instance

### **FromFile(String, Nullable&lt;SixelOptions&gt;)**

Create an ISixelImage from a file path.

```csharp
ISixelImage FromFile(string filePath, Nullable<SixelOptions> sixelOptions)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Image file path

`sixelOptions` [Nullable&lt;SixelOptions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
&gt;Sixel conversion options

#### Returns

[ISixelImage](./webmaster442.windowsterminal.isixelimage.md)<br>
An ISixelImage instance

---

[`< Back`](./)
