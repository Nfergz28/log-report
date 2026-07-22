An Apache-style access log is available at `/app/access.log`.

Read the log and create `/app/report.json` as a valid JSON object containing exactly these fields:

- `total_requests`: the total number of nonempty request lines in the access log.
- `unique_ips`: the number of distinct client IP addresses appearing at the beginning of the request lines.
- `top_path`: the requested path that appears most frequently in the HTTP request field.

For the provided access log, the completed report must contain:

- `total_requests` equal to `6`
- `unique_ips` equal to `3`
- `top_path` equal to `"/index.html"`