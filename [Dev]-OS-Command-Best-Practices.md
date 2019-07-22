## Security Best Practices

1. Whenever possible, use programmatic interfaces for system operations. E.g. use the AWS SDK for Ruby (https://aws.amazon.com/sdk-for-ruby/) instead of `aws s3`. Use FileUtils instead of OS commands to move files.

2. If you really need a shell command, use the appropriate command from Syscall.rb (our own wrapper around Open3) or add more methods to that class. Always use Open3 instead of `system` or `exec` or backticks. Make sure to parameterize the command and avoid string interpolation to mitigate injection points. Example: `Open3.capture3("aws", "s3", "ls", path)` instead of `Open3.capture3("aws s3 ls #{path}")`. The first will always call the `aws` command and pass the parameters into the process memory, which is safer. The latter is wide open to command injections.

3. Run brakeman to review security warnings, ex: `brakeman --no-pager -o brakeman_output.html`

- See also: http://gavinmiller.io/2015/fixing-command-injection-vulnerabilities/