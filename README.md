# r2d Security Advisories

Public advisory database for [r2d](https://github.com/r2d-sh) packages.

## How it works

The `r2d` CLI fetches `advisories.json` from this repo to check installed packages for known security issues. This happens automatically after every command (silent, best-effort) and explicitly via `r2d audit`.

## Advisory format

```json
{
  "version": 1,
  "updated": "2026-03-02T00:00:00Z",
  "advisories": [
    {
      "id": "R2D-2026-0001",
      "canonical": "skill:github.com/example/repo//artifact",
      "severity": "high",
      "title": "Brief description of the issue",
      "description": "Detailed explanation of the vulnerability or risk.",
      "url": "https://github.com/r2d-sh/advisories/issues/1",
      "affected_versions": ["@main", "@v1.0.0"],
      "patched_version": "@v1.0.1",
      "published": "2026-03-02"
    }
  ]
}
```

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique advisory ID (format: `R2D-YYYY-NNNN`) |
| `canonical` | string | Normalized canonical reference of the affected artifact |
| `severity` | string | One of: `critical`, `high`, `medium`, `low` |
| `title` | string | Short summary of the issue |
| `description` | string | Full description of the vulnerability or risk |
| `url` | string | Link to detailed advisory or issue |
| `affected_versions` | string[] | List of affected refs (e.g., `@main`, `@v1.0.0`). Empty = all versions |
| `patched_version` | string | Ref that fixes the issue (e.g., `@v1.0.1`). Empty = no fix available |
| `published` | string | Date the advisory was published (YYYY-MM-DD) |

## Severity levels

- **critical** — Active exploitation, data exfiltration, or arbitrary code execution
- **high** — Significant security risk requiring immediate attention
- **medium** — Moderate risk, should be addressed in normal maintenance
- **low** — Minor issue, informational

## Reporting

To report a security issue with an r2d package, [open an issue](https://github.com/r2d-sh/advisories/issues/new) on this repo.

## Configuration

| Env var | Effect |
|---|---|
| `R2D_ADVISORY_URL` | Override the advisory database URL |
| `R2D_NO_ADVISORY_CHECK` | Set to `1` or `true` to disable auto-check |