[`< Back`](./)

---

# ImageSharpSixelImage

Namespace: Webmaster442.WindowsTerminal.ImageSharp

An implementation of  using SixLabors.ImageSharp for image processing.

```csharp
public sealed class ImageSharpSixelImage : Webmaster442.WindowsTerminal.ISixelImage
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ImageSharpSixelImage](webmaster442.windowsterminal.imagesharp.imagesharpsixelimage)<br>
Implements ISixelImage<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **Width**

```csharp
public int Width { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Height**

```csharp
public int Height { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Methods

### **GetColor(Int32, Int32)**

```csharp
public Color GetColor(int x, int y)
```

#### Parameters

`x` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`y` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

Color<br>

### **FromFile(String, Nullable&lt;SixelOptions&gt;)**

```csharp
public static ISixelImage FromFile(string filePath, Nullable<SixelOptions> sixelOptions)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`sixelOptions` [Nullable&lt;SixelOptions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

#### Returns

ISixelImage<br>

### **FromStream(Stream, Nullable&lt;SixelOptions&gt;)**

```csharp
public static ISixelImage FromStream(Stream stream, Nullable<SixelOptions> sixelOptions)
```

#### Parameters

`stream` [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)<br>

`sixelOptions` [Nullable&lt;SixelOptions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

#### Returns

ISixelImage<br>

### **ToString()**

Encode the image to a Sixel string representation.

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Sixel representation of the image

---

[`< Back`](./)
