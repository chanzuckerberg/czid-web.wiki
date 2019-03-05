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