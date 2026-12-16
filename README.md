# Cluster Toolkit Unified Reports Dashboard

Automated **Daily (Monday–Sunday, all 7 days), 5:00 PM Asia/Kolkata (`11:30 UTC`)**
reporting suite for `GoogleCloudPlatform/cluster-toolkit`, tracking **New PRs (< 14d)**
and **Stale PRs (14–100d)**.

- **Live Dashboard:** https://sriram-quad.github.io/cluster-toolkit-reports/
- **Latest Excel Tracker (11-column `.xlsx` with New & Stale tabs):** https://sriram-quad.github.io/cluster-toolkit-reports/stale_pr_master_tracker.xlsx
- **Latest Daily Text Report:** https://sriram-quad.github.io/cluster-toolkit-reports/stale_pr_chat_alert_latest.txt
- **GitHub Actions Schedule:** `.github/workflows/daily-cluster-toolkit-reports.yml` (3 runs a day: `23 8`, `23 11`, `23 14` UTC)

See [`tools/github/cluster_toolkit_reports/README.md`](tools/github/cluster_toolkit_reports/README.md)
for architecture details and local CLI usage.
