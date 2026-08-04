# OMP Config Backup

My Oh My Pi configuration backup. Restore with one command.

## Restore

```bash
# Replace current config with this backup
cp config.yml ~/.omp/agent/config.yml
```

Or import individual settings:

```bash
# View what's in the JSON export
omp config list --json  # current settings
cat omp-config-backup.json  # backed up settings

# Import specific settings
omp config set theme.dark obsidian
omp config set modelRoles.default "nvidia-cpa/deepseek-v4-pro"
# ...
```

## Files

- `config.yml` — raw config file from `~/.omp/agent/config.yml` (compact)
- `omp-config-backup.json` — full export from `omp config list --json` (detailed)

## Backup

To refresh this backup:

```bash
cp ~/.ompom/config.yml ./config.yml
omp config list --json > omp-config-backup.json
```

---

Backed up: 2026-08-04
OMP version: v17.2.4