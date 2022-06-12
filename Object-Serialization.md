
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
