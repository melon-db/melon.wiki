## Intro

Properties can be defined for each entity: Schema, Table, Column and Storage. The values are passed on to along the hierarchy and can be adjusted for the entity and its children. To avoid naming conflicts, properties should follow the naming convention.

## Naming convention

- Properties have a prefix to indicate its purpose and/or interpreting entity.
- Properties are written in lower [kebab-case](https://en.wikipedia.org/wiki/Kebab_case)

### Reserved prefixes

|name|entity|interpreter
|---|---|---|
|schema-|Schema|
|table-|Table|
|column-|Column|
|storage-|Storage|
|csv-|Storage|[CsvStorage](CSV-files)
|html-|Storage|[HtmlStorage](../html-files)
|properties-|Storage|[PropertiesStorage](File-format\:-Properties)
|xml-|Storage|[XmlStorage](../xml-files)