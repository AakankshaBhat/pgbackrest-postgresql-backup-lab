# pgBackRest Backup Retention Policy

## 1. Overview

This document describes the full-backup retention policy configured and tested in the PostgreSQL 18 pgBackRest lab.
The objective was to understand how pgBackRest manages backup expiration and the dependencies between full, differential, and incremental backups.

## 2. Retention Configuration

The following parameter was configured in `/etc/pgbackrest/pgbackrest.conf`:

```ini
repo1-retention-full=2
```

This configures pgBackRest to retain two full backups according to its full-backup retention policy.

## 3. Initial Backup Chain

The initial backup chain consisted of:

| Backup type | Backup label |
|---|---|
| Full | `20261219-182905F` |
| Differential | `20261219-182905F_20261219-190535D` |
| Incremental | `20261219-182905F_20261219-191143I` |

The differential backup depended on the full backup.The incremental backup depended on the differential backup and its parent full backup.

## 4. Retention Testing

Two additional full backups were created to test the retention policy.

Second full backup:

`20261219-192117F`

Third full backup:

`20261219-192156F`

After the third full backup completed, pgBackRest automatically executed the expiration process.

## 5. Observed Expiration

The pgBackRest log confirmed expiration of the oldest backup set:

```text
expire full backup set 20261219-182905F,
20261219-182905F_20261219-190535D,
20261219-182905F_20261219-191143I
```

The dependent differential and incremental backups were removed along with their parent full backup.The associated WAL archive range that was no longer required by the retained backups was also removed.

## 6. Final Retained Backups

The final `pgbackrest info` output showed:

| Backup type | Backup label | Status |
|---|---|---|
| Full | `20261219-192117F` | Retained |
| Full | `20261219-192156F` | Retained |

Repository status:

`status: ok`

This confirmed that the retention policy operated as expected.

## 7. Key Learnings

- Full-backup retention controls how many full backups are retained.
- Differential and incremental backups depend on their parent backup chain.
- Expiring a full backup also removes dependent differential and incremental backups.
- WAL files no longer required by retained backups can be removed during expiration.
- Backup retention helps manage repository storage while preserving valid backup chains.

## 8. Important Operational Considerations

- Retention settings should be designed around recovery requirements.
- Backup expiration should not be confused with backup validation.
- A successful backup does not prove that a restore will succeed.
- Recovery procedures should be tested independently.
- Retention policies must account for the WAL required to meet recovery objectives.

## 9. Future Enhancements

The following activities are planned for next release:

- Restore from a retained full backup.
- Perform point-in-time recovery (PITR).
- Validate recovered database contents.
- Document recovery testing.