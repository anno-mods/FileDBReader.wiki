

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

# Creating Node Structures 

```C#
BBDocument doc; 

//create Nodes
var tag = doc.CreateTag("MyNodeName");
var attrib1 = doc.CreateAttrib("MyAttribName");
var attrib2 = doc.CreateAttrib("MyAttribWithContent", 53);
var stringAttrib = doc.CreateAttrib("MyStringAttribName", "Content", Encoding.UTF8);

//create Node Structure
tag.AddChildren(attrib1, attrib2, stringAttrib);
doc.AddRoot(tag);
```