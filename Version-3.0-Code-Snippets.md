

# Writing

## Writing the default way

```C#
BBDocument doc; 
using var outStream = new MemoryStream(); 
doc.WriteToStream(outStream);
```

To use a custom version, use: 

```C#
doc.WriteToStream(outStream, BBDocumentVersion.V3);
```

# Loading 

```C#
using var inStream = new MemoryStream(); 
var doc = BBDocument.LoadStream(inStream);
```