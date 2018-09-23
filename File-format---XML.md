## Properties
|name|options|description
|:---|:---|:---
|xml-record-path|*\<path to record entries\>*|set the path to traversal to read the records (e.g. `/root/entries/record`) - **NOTE:** path must start with a slash 
|xml-format|**Elements** \| Attributes|defines the format to store the values: either each value as a separate element beneath the record-root or as attributes to the record element
|xml-indent|*\<any number between 0 and 32\>*|set the number of indent whitespaces (*default: `4`*)
|xml-linebreak|*\<characters defining a linbreak\>*|set the linebreak character, e.g. `\n`, `\r\n` (*default: `\n`*)

## Target file types
- **.xml**

## Location
[melon-core](https://github.com/melon-db/melon/tree/master/melon-core)
#### Implementation
[XmlStorage](https://github.com/melon-db/melon/blob/master/melon-core/src/main/java/net/seesharpsoft/melon/storage/XmlStorage.java)

[XmlStorageAdapter](https://github.com/melon-db/melon/blob/master/melon-core/src/main/java/net/seesharpsoft/melon/storage/XmlStorageAdapter.java)

