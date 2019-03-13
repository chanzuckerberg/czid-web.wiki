### Use `includes`
[Documentation for includes](https://apidock.com/rails/ActiveRecord/QueryMethods/includes)

In the following examples, there is a one-to-many relationship between `MetadataField` and `Metadatum`.
Each `Metadatum` has one `MetadataField`.

**BAD**: `metadata.map(&:metadata_field)` 
  * This makes a separate query (i.e. `SELECT 'metadata_fields'.* FROM 'metadata_fields' WHERE 'metadata_fields'.'id' = 23`) for each metadata_field.

**GOOD**: `metadata.includes(:metadata_field).map(&:metadata_field)`
  * This also makes a single query for all the metadata_fields.