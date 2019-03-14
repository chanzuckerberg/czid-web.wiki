### Use `includes` to avoid tons of extra queries in loops.
*[Documentation](https://apidock.com/rails/ActiveRecord/QueryMethods/includes) for includes.
Also see [Eager Loading of Associations](https://api.rubyonrails.org/classes/ActiveRecord/Associations/ClassMethods.html)*

In the following examples, there is a one-to-many relationship between `MetadataField` and `Metadatum`.
Each `Metadatum` has one `MetadataField`.

**BAD**: `metadata.map(&:metadata_field)` 
  * This makes a separate query (i.e. `SELECT 'metadata_fields'.* FROM 'metadata_fields' WHERE 'metadata_fields'.'id' = 23`) for each metadata_field.

**GOOD**: `metadata.includes(:metadata_field).map(&:metadata_field)`
  * This also makes a single query for all the metadata_fields.

### Caveat 1: "includes" query doesn't actually run until you force resolution 
The compound `includes` query **doesn't actually run** until you ask for objects, via a method like `.map`, `.each`, or `.first`.

Thus, if you do 
```
host_genomes = HostGenome.where(name: unique_names)
      .includes(:metadata_fields)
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
      .includes(:metadata_fields).to_a

metadata["rows"].each |row|
 host_genome = host_genomes.select { |host_genome| host_genome.name == row[host_genome_index]}.first
end
```

### Caveat 2: A SQL query will run whenever you call "where"

Take a look at this code:
```
Sample.where(id: [1,2,3]).includes(host_genome: [:metadata_fields])
  .map{ |sample| sample.host_genome.metadata_fields.where(is_required: 0) }
```

All of the necessary data to figure out which `metadata_fields` have `is_required: 0` has already been fetched by the time you get to the `map` block.

Nevertheless, because you called `where`, **this will make another X SQL queries**.

To avoid this, use select instead:
```
Sample.where(id: [1,2,3]).includes(host_genome: [:metadata_fields])
  .map{ |sample| sample.host_genome.metadata_fields.select { |x| x.is_required == 0 } }
```