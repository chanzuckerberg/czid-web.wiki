### Use `includes`
*[Documentation](https://apidock.com/rails/ActiveRecord/QueryMethods/includes) for includes.
Also see [Eager Loading of Associations](https://api.rubyonrails.org/classes/ActiveRecord/Associations/ClassMethods.html)*

In the following examples, there is a one-to-many relationship between `MetadataField` and `Metadatum`.
Each `Metadatum` has one `MetadataField`.

**BAD**: `metadata.map(&:metadata_field)` 
  * This makes a separate query (i.e. `SELECT 'metadata_fields'.* FROM 'metadata_fields' WHERE 'metadata_fields'.'id' = 23`) for each metadata_field.

**GOOD**: `metadata.includes(:metadata_field).map(&:metadata_field)`
  * This also makes a single query for all the metadata_fields.

### Important gotcha
The bulk `includes` query **doesn't actually run** until you call something like `.map` or `.each`.

Thus, if you do 
```
host_genomes = HostGenome.where(name: unique_names)
      .includes(:metadata_fields, :required_metadata_fields)
```

and then

```
metadata["rows"].each |row|
  host_genome = host_genomes.where(name: row[host_genome_index]).first
end
```

**you will still run the query X times**. This is because we didn't call anything like `.map` or `.each` to force the query to resolve.

To fix this, one approach is to convert to an array, which forces the query to resolve:
```
host_genomes = HostGenome.where(name: unique_names)
      .includes(:metadata_fields, :required_metadata_fields).to_a

metadata["rows"].each |row|
 host_genome = host_genomes.select { |host_genome| host_genome.name == row[host_genome_index]}.first
end
```
