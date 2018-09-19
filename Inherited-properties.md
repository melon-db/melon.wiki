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
|csv-|Storage|[CsvStorage](File-format---CSV)
|html-|Storage|[HtmlStorage](File-format---HTML)
|properties-|Storage|[PropertiesStorage](File-format---Properties)
|xml-|Storage|[XmlStorage](File-format---XML)