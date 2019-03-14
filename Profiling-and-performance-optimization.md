### Rack Mini Profiler
- Disabled by default. Add param `?pp=enable` to enable or `?pp=disable` to disable for your session.
- Also flamegraphs and memory profiling: https://github.com/MiniProfiler/rack-mini-profiler
- Install [Rails Panel](https://chrome.google.com/webstore/detail/railspanel/gjpfobpafnhjhbajcjgccbbdofdckggg?hl=en-US) to see AJAX requests as well.

### See also
- [ActiveRecord Best Practices (Back-end)](https://github.com/chanzuckerberg/idseq-web/wiki/ActiveRecord-Best-Practices-(Back-end))
- Datadog and Honeycomb (https://ui.honeycomb.io/czi-biohub) although we are not currently sending trace-level data (so log-level controller calls).
- We have some manual log lines such as "Data processing took x seconds" throughout the code. You can search for it easily in Datadog and your code editor. Use Live Tail on Datadog to see your requests logged in production.
- CloudWatch dashboards and metrics for system-wide monitoring: https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#dashboards:name=IDseq-Overview-Dashboard