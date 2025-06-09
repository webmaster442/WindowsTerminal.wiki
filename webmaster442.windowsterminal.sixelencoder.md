[`< Back`](./)

---

# SixelEncoder

Namespace: Webmaster442.WindowsTerminal

Sixel image protocol encoder
 Based on: https://github.com/trackd/Sixel

```csharp
public static class SixelEncoder
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SixelEncoder](./webmaster442.windowsterminal.sixelencoder.md)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **Encode(ISixelImage)**

Encode an ISixelImage into a Sixel string.
 ISixelImage is an interface that represents an RGB image that can be encoded into Sixel format.
 Implmentations of ISixelImage are in Webmaster442.WindowsTerminal.ImageSharp package and WindowsTerminal.SkiaSharp package.

```csharp
public static string Encode(ISixelImage image)
```

#### Parameters

`image` [ISixelImage](./webmaster442.windowsterminal.isixelimage.md)<br>
An ISixelImage to encode

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Sixel encoded string

---

[`< Back`](./)
