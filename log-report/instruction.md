An Apache access log is available at:

/app/access.log

Generate a JSON report named

/app/report.json

The report must contain the following fields:

- total_requests
- unique_ips
- top_path

where

1. total_requests is the total number of log entries.
2. unique_ips is the number of distinct client IP addresses.
3. top_path is the most frequently requested URL path.

Success criteria

1. The report is valid JSON.
2. It is saved as /app/report.json.
3. The values accurately reflect the contents of access.log.