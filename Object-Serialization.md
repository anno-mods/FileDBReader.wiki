# Object Serialization

Starting with Release 2.1, the FileDBSerializer Library supports Object Serialization and Deserialization.

```CSharp 
using FileDBSerializing.ObjectSerializer;
```

## Sample Code

Sample Serialization: 
```C#
MyObjectType Object = new MyObjectType()
Stream Result = FileDBConvert.SerializeObject<MyObjectType>(Object, new FileDBSerializerOptions() { Version = FileDBDocumentVersion.Version2 });
```

Sample Deserialization:
```C#
MyObjectType Result = FileDBConvert.DeserializeObject<MyObjectType>(MyFileDBStream, new FileDBSerializerOptions() { Version = FileDBDocumentVersion.Version2 });
```

## Prerequisites
- You can serialize public Properties with get and set access, not Fields.

```C#
public int TestInt { get; set; }
```
- For now, the only enumerables supported are Arrays.

- Strings are a bit of a sketchy topic because of encoding, since it must be known for each String or String[] Property individually. In order to manage that, you can use [EncodingAwareStrings](https://github.com/anno-mods/FileDBReader/wiki/Using-the-FileDB-Library-in-C%23#encodingawarestrings) as a datatype. 

## OnSerialized method

If an object has a public `OnSerialized()` method, it will be invoked after it has been deserialized.

## FlatArrayAttribute 

On occasions like maptemplates, you will sometimes find arrays that are not contained by any wrapping tag, providing you with the following structure:
```YAML
MapTemplate
  ElementCount
  PlayableArea
  TemplateElement
    SomeValues
  TemplateElement
    SomeValues
  TemplateElement
    SomeValues
```

for ease of serialization, an Array can be marked with the FlatArray attribute. Each Array Entry will be named after the properties Name. 
```CSharp
class MapTemplate
{
    [FlatArray]
    public TemplateElement[] TemplateElement { get; set; }
}
```

## Options

in class FileDBSerializerOptions:

- Version: Specifies the version used for serialization.
- DefaultEncoding: Default Encoding used for Strings that aren't specified as EncodingAwareStrings
- IgnoreMissingProperties: Ignores missing property errors during deserialization
- SkipDefaultedValues: Only serializes a value if it is not 0 (for Value Types) or null (for reference types)

## Nullable Types
- Nullable<T> is treated exactly like T. 
