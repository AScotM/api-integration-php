# api-integration-php v1.1.0

Dependency-free (no Composer) CLI REST client for PHP 8.1+ with the cURL extension. GPL-3.0-or-later.

## Installation

On Fedora and RHEL-compatible distributions: `sudo dnf install php-cli php-curl`.

## Examples

```sh
php main.php --help
php main.php --self-test
php main.php get posts/1 --diagnostics
php main.php get posts --pages 3 --page-size 5
php main.php post posts --data-file payload.json
php main.php get posts/1 --max-response 1048576 --budget 20
```

Use API_TOKEN or API_KEY environment variables rather than command-line secrets. TLS verification is enabled; redirects are disabled. Custom headers over HTTP require explicit --allow-http-auth. Output URLs omit query strings, but response bodies and path segments can still contain secrets; protect output files. Do not use untrusted endpoints as an SSRF security boundary.

Response bodies are bounded per request (8 MiB by default); pagination aggregates results in memory. The retry budget applies per request, not the entire pagination run. GET and HEAD retry selected transient errors. Timing fields are cumulative milestones from the start of the cURL transfer, not independent phase durations. JSON objects and arrays are preserved; large response integers are represented as strings. Page-based pagination expects a top-level array. Cursor and offset pagination, nested collection extraction, custom CA configuration and ANSI colors are deferred.

Offline tests cover argument parsing, numeric limits, header names, JSON object fidelity, HTTP credential rejection, origin and encoded traversal rejection. Live HTTP testing requires cURL and was not performed in the build environment.
