In an effort to make this compression freely accessible and easy to include in any project without having to take the extra step through xml, the project also generates a serialization library (FileDBSerializer.dll) that provides fast and easy-to-use serialization. 

# FileDBDocument Object Structure Documentation

You can view the full source of the Object Structure [here](https://github.com/anno-mods/FileDBReader/blob/master/FileDBSerializer/FileDBSerializer/FileDBSerialization/DocumentElements.cs)

## interface IFileDBDocument

At top level, there is a IFileDBDocument interface, which provides:

```C#
//root level FileDBNodes
List<FileDBNode> Roots { get; set; }
//TagSection of the document
TagSection Tags { get; set; }
//Number of root level Elements
int ELEMENT_COUNT { get; }
//Version of the document
int VERSION { get; }
//Offset to the tag section offsets. This is relative to the End of the File.
int OFFSET_TO_OFFSETS { get; }
//Magic Bytes
byte[] MAGIC_BYTES { get; }
//Number of Magic Bytes
int MAGIC_BYTE_COUNT { get; }

IEnumerable<FileDBNode> SelectNodes(String LookupPath)
FileDBNode SelectSingleNode(String LookupPath)
```

> This interface has two implementations by default, one for each file version. 

## abstract class FileDBNode

```C#
//The parent Document of the node
FileDBDocument ParentDoc
//The parent tag of the node. in case of root elements, this will be null.
Tag Parent
//Bytesize of the Node content. in case of tags, this will be 0.
int Bytesize
//ID of the Node. The ID refers to a name in the TagsSection.
int ID
//FileDBNodeType can be either Tag or Attrib
FileDBNodeType NodeType

//returns the Name of the Node, taken from the parent documents TagSection.
String GetID()
```

## class Tag (extends FileDBNode)
```C#
//All the child Nodes
List<FileDBNode> Children
//Number of Children in this tag
int ChildCount

IEnumerable<FileDBNode> SelectNodes(String LookupPath)
FileDBNode SelectSingleNode(String LookupPath)
```

## class Attrib (extends FileDBNode)
```C#
//A buffer that stores the content of this Attrib. Note: Bytesize is synchronized with the bytesize of this Content.
byte[] Content
```

## class TagSection
```C#
//Dictionary that maps ushort IDs to String TagNames. the tuple (1, "None") is always part of this dictionary, but must not be (de-)serialized!
Dictionary<ushort, String> Tags;
//Dictionary that maps ushort IDs to String AttribNames. the tuple (32768, "None") is always part of this dictionary, but must not be (de-)serialized
Dictionary<ushort, String> Attribs;
```


# Find out version of a document

You can always call `VersionDetector.GetCompressionVersion(Stream s);` to figure out the version of a compressed document.

# Serializing Usage

the following code example shows how to serialize the FileDBDocument filedbDoc into a Stream.

```C#
using System.IO;
using FileDBSerializing;

class Serializing
{
    public static void Main(String[] args)
        {
            FileDBSerializer serializer = new FileDBSerializer();
            Stream outstream = serializer.Serialize(V2Document, new MemoryStream());
        }
}
```

> the Serialize method takes in any stream, serializes into it and returns the result. This means you could also serialize directly to, i.e. a FileStream, if you wanted to do so.

> Be aware that serializing into a FileStream directly comes at a significant performance loss. Instead, I would recommend to serialize into a MemoryStream and then copying the result into a FileStream.


# Deserializing Usage

The Deserializer class is generic to the FileDBDocument Interface. 

```C#
using System.IO;
using FileDBSerializing;

class Deserializing
{
    public static void Main(String[] args)
        {
            FileStream fs = File.OpenRead("test.bin");

            FileDBSerializer<FileDBDocument_V2> deserializer = new FileDBSerializer<FileDBDocument_V2>();
            FileDBDocument fileDbDoc = deserializer.Deserialize(fs);
        }
}
```

> You need to know the version of a document before deserializing. 

# Node Lookups

You can run very primitive and simple Node Lookups by Node Names in the DOM structure, separated by "/" 

```
Root1
    ChildA
        ChildChildA
    ChildB
    ChildC
        ChildChildB
        ChildChildB
        ChildChildB
```

In the above Node Structure "document", you can look up ChildA with:

```C#
document.SelectSingleNode("Root1/ChildA");
```

> This will return a single FileDBNode.

You can also select all Nodes matching a pattern at once: 

```C#
document.SelectNodes("Root1/ChildC/ChildChildB")
```

will select all three ChildChildB nodes.

> This Lookup will return an IEnumerable<FileDBNode>.

> You can also run lookups for Tags. in this case, the lookup will treat the Tags' children as root level.

If you want to use it, the extension method SelectNodes(String Lookup) is available for every IEnumerable<FileDBNode>.

## Lookup Filters

There are overloads for SelectNodes and SelectSingleNode taking in an additional parameter of the `delegate bool LookupCondition(FileDBNode node)` so you can pass in your own per-node-filtering functions. 

```C#
SelectNodes(Collection, Lookup, node => node.GetName().Equals("None"))
```

## Additional Lookups

`SelectSingleTag(String Lookup)` will return the first node matching Lookup that also is a Tag. Analog to this, `SelectSingleAttrib(String Lookup)` will return the first Attrib node that matches Lookup. 