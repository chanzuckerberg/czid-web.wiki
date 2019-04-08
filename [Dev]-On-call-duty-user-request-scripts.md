### How to batch download Non-Host Contigs Summaries

```
Sample.where(project_id: 1).each do |sample|
  if sample.name.start_with?("CMS001", "CMS002")
    stdout, stderr, status = Open3.capture3("aws s3 ls s3://bucket/contigs/#{sample.name}/contigs_summary.csv")
    next if status.exitstatus == 0

    begin
      local_file = sample.pipeline_runs[0].generate_contig_mapping_table
      puts Open3.capture3("aws s3 cp #{local_file} s3://bucket/contigs/#{sample.name}/contigs_summary.csv")
    rescue
      puts "FAILED: " + sample.name
    end
  end
end
```

##### Second example
```
Client = Aws::S3::Client.new
["2019mBAL-VAP", "VAP-2017-NEB", "VAP"].each do |project_name|
  Sample.where(project: Project.find_by(name: project_name)).each do |sample|
    dst = "s3://bucket/contigs_summaries/#{sample.project.name}/#{sample.name.tr(" ", "_")}_contigs_summary.csv"
    stdout, stderr, status = Open3.capture3("AWS_ACCESS_KEY_ID=your_id AWS_SECRET_ACCESS_KEY=your_key aws s3 ls #{dst}")
    if status.exitstatus == 0
      puts "SKIP: " + sample.name
      next
    end

    begin
      local_file = sample.pipeline_runs[0].generate_contig_mapping_table
    rescue => e
      puts "ERROR: " + sample.name
      next
    end

    tmp = Tempfile.new
    tmp.write(File.read(local_file))
    tmp.close
    File.delete(local_file) if File.exist?(local_file)
    puts Open3.capture3("AWS_ACCESS_KEY_ID=your_id AWS_SECRET_ACCESS_KEY=your_key aws s3 cp #{tmp.path.to_s} #{dst}")
    tmp.unlink
  end
end
```

### How to batch download contigs fastas and put them in another account
```
Client = Aws::S3::Client.new
project_name = "2019mBAL-VAP"
Sample.where(project: Project.find_by(name: project_name)).reverse_each do |sample|
  dst = "s3://bucket/contigs/#{sample.project.name}/#{sample.name.tr(" ", "_")}.fasta"
  stdout, stderr, status = Open3.capture3("AWS_ACCESS_KEY_ID=your_id AWS_SECRET_ACCESS_KEY=your_key aws s3 ls #{dst}")
  if status.exitstatus == 0
    puts "SKIP: " + sample.name
    next
  end

  begin
    src = sample.pipeline_runs[0].contigs_fasta_s3_path
    uri_parts = src.split("/", 4)
    bucket = uri_parts[2]
    key = uri_parts[3]
    resp = Client.get_object(bucket: bucket, key: key)
  rescue => e
    puts "ERROR: "
    puts src
    next
  end

  tmp = Tempfile.new
  tmp.write(resp.body.read)
  tmp.close
  puts Open3.capture3("AWS_ACCESS_KEY_ID=your_id AWS_SECRET_ACCESS_KEY=your_key aws s3 cp #{tmp.path.to_s} #{dst}")
  tmp.unlink
end
```

### How to rename files from pipeline run ids -> sample names from a phylo_tree.json
```
import json
f = open("phylo_tree (3).json")
a = f.read()
b = json.loads(a)
c = list(b["targets"].values())
flat_list = [item for sublist in c for item in sublist]
d = flat_list

import os
e = set(os.listdir("your/folder"))
for f in d:
  if f not in e:
    print(f)

mapping = b["steps"][100]["additional_attributes"]["sample_names_by_run_ids"]

# Renaming the files
for filename in os.listdir("."):
  key = filename.replace(".fasta", "")
  if key in mapping:
    os.rename(filename, mapping[key] + ".fasta")
    #print(mapping[key] + ".fasta")
```

### How to recursively change object permissions
```
for f in `AWS_ACCESS_KEY_ID=your_id AWS_SECRET_ACCESS_KEY=your_key aws s3 ls s3://bucket/contigs/ --recursive | grep contigs_summary.csv | tr -s ' ' | cut -d ' ' -f4`
do
  aws s3api put-object-acl --bucket bucket --key $f --acl bucket-owner-full-control
done
```

### How to send a manual password reset link
```
user = User.find_by(email: "their_email@email.com")
raw, enc = Devise.token_generator.generate(User, :reset_password_token)
user.reset_password_token   = enc
user.reset_password_sent_at = Time.now.utc
user.save(validate: false)

Send them this link: https://idseq.net/users/password/edit?reset_password_token=put_raw_here
```