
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

## Lookup Paths 

Lookups always start at the node you call them on, In case of a document, at root level. Lookup work by node name, seperated by `/`. Contrary to Xpath, there is no leading `/`, you begin the lookup right with the first node name. 

> There is no support for regex, pattern matching or similar whatsoever, just plain node names. 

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

## Lookup Filters

There are overloads for SelectNodes and SelectSingleNode taking in a delegate function  `bool LookupCondition(FileDBNode node)` so you can pass in your own per-node-filtering functions like in the following example:

```C#
SelectNodes(Collection, Lookup, node => node.GetName().Equals("None") && node is Tag)
```

> This will select all Tags named None
