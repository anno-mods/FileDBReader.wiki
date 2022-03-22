In an effort to make this compression freely accessible and easy to include in any project without having to take the extra step through xml, the project also generates a library (FileDBSerializer.dll) that provides fast and easy-to-use object serialization and a DOM node structure to work on.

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
//Version of the document as enum entries
FileDBDocumentVersion VERSION { get; }
//Offset to the tag section offsets. This is relative to the End of the File.
int OFFSET_TO_OFFSETS { get; }
//Magic Bytes
byte[] MAGIC_BYTES { get; }
//Number of Magic Bytes
int MAGIC_BYTE_COUNT { get; }
//maximum used Attrib ID in the document
ushort MAX_ATTRIB_ID { get; set; }
//maximum used Tag ID in the document
ushort MAX_TAG_ID { get; set; }

//adds an Attrib with the provided Name to the current document.
Attrib AddAttrib(String Name);

//adds a Tag with the provided Name to the current document
Tag AddTag(String Name)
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

//returns the ID of the Node
String GetID();
//returns the Name of the Node, taken from the parent documents TagSection.
String GetName();
```

## class Tag (extends FileDBNode)
```C#
//All the child Nodes
List<FileDBNode> Children
//Number of Children in this tag
int ChildCount
```

## class Attrib (extends FileDBNode)
```C#
//A buffer that stores the content of this Attrib. Note: Bytesize is synchronized with the bytesize of this Content.
byte[] Content
```

## class TagSection
```C#
//Dictionary that maps ushort IDs to String TagNames. the tuple (1, "None") is always part of this dictionary, but will not be written in the file.
Dictionary<ushort, String> Tags;
//Dictionary that maps ushort IDs to String AttribNames. the tuple (32768, "None") is always part of this dictionary, but will not be written in the file.
Dictionary<ushort, String> Attribs;
```


# Find out version of a document

You can always call `VersionDetector.GetCompressionVersion(Stream s);` to figure out the version of a compressed document.

# Writing a DOM structure to a Stream

the following code example shows how to serialize the FileDBDocument filedbDoc into a Stream.

```C#
using System.IO;
using FileDBSerializing;

class WriteDocument
{
    public static void Main(String[] args)
    {
        DocumentWriter writer = new DocumentWriter();
        Stream outstream = writer.WriteFileDBToStream(V2Document, new MemoryStream() );
    }
}
```

> the WriteFileDBToStream method takes in any stream, serializes into it and returns the result. This means you could also serialize directly to, i.e. a FileStream, if you wanted to do so. But, be aware that serializing into a FileStream directly comes at a significant performance loss. If you don't value your memory, just serialize to a memorystream and copy it to a FileStream.

# Loading a DOM structure from a File

The DocumentParser class is generic to the IFileDBDocument Interface. 

```C#
using System.IO;
using FileDBSerializing;

class LoadFileDb
{
    public static void Main(String[] args)
    {
        FileStream fs = File.OpenRead("test.bin");

        DocumentParser<FileDBDocument_V2> loader = new DocumentParser<FileDBDocument_V2>();
        FileDBDocument fileDbDoc = loader.LoadFileDBDocument(fs);
    }
}
```

> You need to know the version of a document before loading the file. 

# Node Lookups

```C#
using FileDBSerializing.LookUps;
```

Importing the Namespace will give you the option to run very primitive and simple Node Lookups by Node Names in the DOM structure. 

## New Methods

These Lookup methods can be run on [IFileDBDocument](https://github.com/anno-mods/FileDBReader/wiki/Using-the-FileDB-Serializing-Library-in-C%23/_edit#interface-ifiledbdocument), [Tag](https://github.com/anno-mods/FileDBReader/wiki/Using-the-FileDB-Serializing-Library-in-C%23/_edit#class-tag-extends-filedbnode), or on any `IEnumerable<FileDBNode>`. 

```C#
//Selects a Collection of Nodes that match the lookup
IEnumerable<FileDBNode> SelectNodes(String Lookup);
//Selects a Collection of Nodes that match the lookup and the provided LookupCondition
IEnumerable<FileDBNode> SelectNodes(String Lookup, LookupCondition condition);
//Selects the first Node matching the Lookup
FileDBNode SelectSingleNode(String Lookup);
//Selects the first Node matching the Lookup and the provided LookupCondition
FileDBNode SelectSingleNode(String Lookup, LookupCondition condition)
```

## Lookup Filters

There are overloads for SelectNodes and SelectSingleNode taking in an additional parameter of the `delegate bool LookupCondition(FileDBNode node)` so you can pass in your own per-node-filtering functions like in the following example:

```C#
SelectNodes(Collection, Lookup, node => node.GetName().Equals("None") && node is Tag)
```

> This will select all Tags named None

## Sample Lookup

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

You can also select all Nodes matching a pattern at once: 

```C#
document.SelectNodes("Root1/ChildC/ChildChildB")
```

> This will select all three ChildChildB nodes.

# Object Serialization

Starting with Release 2.1, the Library supports Object Serialization and Deserialization.

## Limitations
- You can serialize public Properties with get and set access, not Fields.

```C#
public int TestInt { get; set; }
```
- For now, the only enumerables supported are Arrays.

- Strings are a bit of a sketchy topic because of encoding, since it must be known for each String or String[] Property individually. In order to manage that, you can use EncodingAwareStrings as a datatype. 

## How to Use

Sample Serialization: 
```C#
MyObjectType Object = new MyObjectType()
Stream Result = FileDBConvert.SerializeObject<MyObjectType>(Object, new FileDBSerializerOptions() { Version = FileDBDocumentVersion.Version2 });
```

Sample Deserialization:
```C#
MyObjectType Result = FileDBConvert.DeserializeObject<MyObjectType>(MyFileDBStream, new FileDBSerializerOptions() { Version = FileDBDocumentVersion.Version2 });
```

# EncodingAwareStrings

```C#
using FileDBSerializing.EncodingAwareStrings;
```

These Strings an implementation that offer convenient access to a string that knows its Encoding. 

Constructors: 

```C#
//assigns the value of S to the EncodingAwareString upon construction
public UTF8String(String s)

//assigns the value of b to the EncodingAwareString upon construction
public UTF8String(byte[] b)
```

Properties: 

```C#
public StringBuilder Content { get; }
```

The Content StringBuilder is meant to enable manipulation on the content in a non-destructive manner. 

Methods:

```C#
//returns the byte representation of the string in its encoding
public byte[] GetBytes();
//returns the String itself
public String ToString();
//Returns a deep copy of the string as a UTF8String
public UTF8String ToUTF8();
//Returns a deep copy of the string as a UnicodeString 
public UnicodeString ToUnicode();
//Returns a deep copy of the string as a UTF32String  
public UTF32String ToUTF32();
//Returns a deep copy of the string as a ASCIIString 
public ASCIIString ToAscii();
```

- you can implicitly assign an EncodingAwareString from a String and vice-versa.
- You can implicitly assign an EncodingAwareString from a byte array.