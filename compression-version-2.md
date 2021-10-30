Compression version 2 is based on Compression version 1, of which a detailed explanation can be found [here](https://github.com/lysannschlegel/RDAExplorer/wiki/file.db-format)

# Sections

| Offset | Field | Size |
|--------|-------|------|
| 0 | content section | variable |
| X | Tag section | variable | 
| Y | Attribs section | variable |
| -16 | offset to Tag section (X) | 4 |
| -12 | offset to Attribs section (Y) | 4 | 
| -8 | Magic Bytes | 8 |

# Node Structure

```Attribute Node (A node that holds actual data): <Int32 bytesize> <Int32 ID> <Content>```

Content is stored in 8 byte data blocks. If content is not dividable by 8, the end is filled up with 0x00 until it is. These extra bytes do not count towards the bytesize of the attribute. 

```Tag Node (Just a wrapping node): <Int32 bytesize> <Int32 ID> <childnodes> <8 bytes End_of_Node>```

# Content Section

This format is a document tree (similar to xml) in which node names are replaced by integer IDs. At the end of the file, there is a dictionary containing a mapping of IDs to their real name. 
> If the content section is not dividable by 8, it is filled up with 0x00 as well. 

# Tags and Attrib Section

Both Tags and Attrib Section follow the same pattern.

| Element | Notes | 
|-|-|
| Count of Structure Tags | Int32 |
| Array of Tag/Attrib IDs | Int16 per Tag ID | 
| Array of Tag/Attrib Names | 0-terminated ASCII String |
| Fill Bytes | Fill up with 0x00 until the block size is divisable by 8 |

# IDs 
IDs are still only available in a 16 bit range, even though the content section uses them in 32 bit representation. 
Otherwise, ID naming convention is exactly the same as in version 1. 

# Magic Bytes 

The magic bytes are 8, -2 in Int32:
`0x08 0x00 0x00 0x00 0xFE 0xFF 0xFF 0xFF`
