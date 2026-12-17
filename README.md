# Hosted macOS test sample

A standalone smoke test for GitHub Actions on a GitHub-hosted Apple Silicon Mac.
The workflow compiles a small Swift fixture, checks two cases, confirms AppKit is
available, and records its runner and commit in the job summary.
