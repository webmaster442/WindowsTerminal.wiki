[`< Back`](./)

---

# Size

Namespace: Webmaster442.WindowsTerminal

Represents an image Size

```csharp
public struct Size
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Size](./webmaster442.windowsterminal.size.md)<br>
Implements [IEquatable&lt;Size&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute)

## Properties

### **Width**

Image Width

```csharp
public int Width { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Height**

Image Height

```csharp
public int Height { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **Size(Int32, Int32)**

Creates a new Size instance with the specified width and height.

```csharp
Size(int width, int height)
```

#### Parameters

`width` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
width

`height` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
height

## Methods

### **ToString()**

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **GetSize(Size, Size, SizeMode)**

Calculates the size of an image based on the maximum size, image size, and size mode.

```csharp
Size GetSize(Size maxSize, Size imageSize, SizeMode sizeMode)
```

#### Parameters

`maxSize` [Size](./webmaster442.windowsterminal.size.md)<br>
Maximum avaliable size

`imageSize` [Size](./webmaster442.windowsterminal.size.md)<br>
Image size

`sizeMode` [SizeMode](./webmaster442.windowsterminal.sizemode.md)<br>
Size mode

#### Returns

[Size](./webmaster442.windowsterminal.size.md)<br>
A final, calculated size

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

### **Equals(Size)**

```csharp
bool Equals(Size other)
```

#### Parameters

`other` [Size](./webmaster442.windowsterminal.size.md)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
