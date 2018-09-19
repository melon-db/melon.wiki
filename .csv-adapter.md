## Properties
|name|options|description
|:---|:---|:---
|csv-delimiter|*\<any character\>*|defines which character separates the values in a row (*default:* **,**)
|csv-header|**true** \| false|set to false if the first row is a data row
|csv-trim|**true** \| false|set to false to keep leading and trailing whitespaces

## Target file types
- **.csv**

## Location
[melon-csv](https://github.com/melon-db/melon/tree/master/melon-csv)
#### Implementation
[CsvStorage](https://github.com/melon-db/melon/blob/master/melon-csv/src/main/java/net/seesharpsoft/melon/storage/CsvStorage.java)

[CsvStorageAdapter](https://github.com/melon-db/melon/blob/master/melon-csv/src/main/java/net/seesharpsoft/melon/storage/CsvStorageAdapter.java)

