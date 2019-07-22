## Use `includes` to avoid tons of extra queries in loops.

*[Documentation](https://apidock.com/rails/ActiveRecord/QueryMethods/includes) for includes.
Also see [Eager Loading of Associations](https://api.rubyonrails.org/classes/ActiveRecord/Associations/ClassMethods.html)*

`includes` basically creates a complex `join` query to prefetch data in bulk.

**BAD**: `metadata.map(&:metadata_field)` 
  * This makes a separate call to the `metadata_fields` table for each metadatum object.

**GOOD**: `metadata.includes(:metadata_field).map(&:metadata_field)`
  * This also makes a single query to fetch all the metadata_fields.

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

### Caveat 2: Calling "where" inside loops.

Take a look at this code:
```
Sample.where(id: [1,2,3]).includes(host_genome: [:metadata_fields])
  .map{ |sample| sample.host_genome.metadata_fields.where(is_required: 0) }
```

All of the necessary data to figure out which `metadata_fields` have `is_required: 0` has already been fetched by the time you get to the `map` block.

Nevertheless, because you called `where` inside the loop, **this will make another X SQL queries**. Rails is not smart enough to realize that the data has already been fetched.

To avoid this, use select instead:
```
Sample.where(id: [1,2,3]).includes(host_genome: [:metadata_fields])
  .map{ |sample| sample.host_genome.metadata_fields.select { |x| x.is_required == 0 } }
```

### Caveat 3: Complex access-controlled queries with `joins` may create a new scope and break ordering
- Example of a bug we had: In SamplesHelper#format_samples, we added a samples.includes(:pipeline_runs, :host_genome, :project, :input_files, :user). In Sample.rb we have `has_many :pipeline_runs, -> { order(created_at: :desc) }` and also in `sample.viewable` a `joins(:project)` and all of these were stacked on top of each other. So the combination of all of these seemed to create a new scope that didn't have the ordering applied. Removing the `includes` fixed the issue, and setting the viewable to `all` would also fix the issue but we decided to make an explicit first_pipeline_run function.

## Use `activerecord-import` for bulk creates and updates.

If you just use the base ActiveRecord methods, every single insert requires a separate SQL call. If you need to insert thousands of items, this can take a lot of time.

You can use `activerecord-import` to do bulk creates and updates.

Example:
```
metadata_to_save = [] # Put all non-saved Metadatum objects in this array.

# Keys to update if an existing record is found (based on id)
update_keys = [:raw_value, :string_validated_value, :number_validated_value, :date_validated_value]

# Also perform Rails model validation.
results = Metadatum.import metadata_to_save, validate: true, on_duplicate_key_update: update_keys

# Errors for failed instances.
results.failed_instances.each do |model|
  errors.push(model.errors.full_messages[0])
end
```

## Security Best Practices

1) Whenever possible, parameterize the statement so that the structure of the query can't be changed by user input. Avoid string interpolation, which introduces potential injection points. Example: `model.where("project_id in (?)", editable_project_ids)` instead of `model.where("project_id in (#{editable_project_ids.join(',')})")`. Remember that you would still need to check access control for allowed values.

If string interpolation is unavoidable:

2) Ensure there is a whitelist for acceptable and expected parameter values right before the query. Discard any input that doesn't match and consider alerting on suspicious requests. Example: In `TaxonLineage.where("#{level}_taxid")`, check that `level` is on a list of level values.

3) Consider using ActiveRecord quoting methods around query parameters (https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/Quoting.html).

4) Consider using ActiveRecord sanitize_sql methods (https://api.rubyonrails.org/classes/ActiveRecord/Sanitization/ClassMethods.html). Note: these are protected methods.

5) If all else fails, use manual input sanitization methods such as a pattern whitelist. Note: This may give a false sense of security and be possible to bypass.

Also, run brakeman to review security warnings, ex: `brakeman --no-pager -o brakeman_output.html`