# PostgreSQL Backup and WAL Archiving with pgBackRest

## 1. Overview

This document describes the pgBackRest configuration, stanza initialization, PostgreSQL WAL archiving, and backup operations implemented in the local PostgreSQL 18 lab.
The backup repository is configured on the local filesystem.

- PostgreSQL version: 18.6
- pgBackRest version: 2.58.0
- Stanza: `pg18-lab`
- Repository: `/var/lib/pgbackrest`
- PostgreSQL data directory: `/var/lib/postgresql/18/main`

## 2. pgBackRest Configuration

Configuration file:

`/etc/pgbackrest/pgbackrest.conf`

Example configuration:

```ini
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=2
start-fast=y
process-max=2
log-level-console=info

[pg18-lab]
pg1-path=/var/lib/postgresql/18/main
pg1-port=5432
```

The configuration defines the repository, retention policy, parallel processing, and PostgreSQL cluster location.

## 3. PostgreSQL WAL Archiving

WAL archiving was enabled using PostgreSQL configuration parameters.

```sql
ALTER SYSTEM SET archive_mode = 'on';

ALTER SYSTEM SET archive_command =
'pgbackrest --stanza=pg18-lab archive-push %p';
```

PostgreSQL was restarted to activate archive mode.

Configuration verification:

```sql
SHOW archive_mode;
SHOW archive_command;
```

Expected values:

- `archive_mode`: `on`
- `archive_command`: `pgbackrest --stanza=pg18-lab archive-push %p`

### WAL Archiving Workflow

1. PostgreSQL generates WAL records.
2. Completed WAL segments become eligible for archiving.
3. PostgreSQL executes the configured `archive_command`.
4. pgBackRest archives the WAL segment into the configured repository.
5. Archived WAL is available for backup consistency and future recovery operations.

## 4. Stanza Creation

Create the stanza using:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab stanza-create
```

Validate the stanza and archive configuration:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab check
```

The validation completed successfully, including confirmation that a WAL segment was archived.

## 5. Full Backup

A full backup captures the complete database cluster.

Command:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab --type=full backup
```

Initial backup label:

`20261219-182905F`

Observed repository backup size: approximately 5.9 MB.

## 6. Differential Backup

A differential backup captures changes since the latest full backup.Additional test rows were inserted into the lab database before creating the differential backup.

Command:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab --type=diff backup
```

Backup label:

`20261219-182905F_20261219-190535D`

Observed additional repository backup size: approximately 709 B.

## 7. Incremental Backup

An incremental backup captures changes since the latest backup, whether full, differential, or incremental.
Additional test rows were inserted before creating the incremental backup.

Command:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab --type=incr backup
```

Backup label:

`20261219-182905F_20261219-191143I`

Observed additional repository backup size: approximately 760 B.The incremental backup depended on the preceding differential backup and its full backup.

## 8. Backup Inspection

Inspect the backup metadata and backup chain:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab info
```

The output provides:

- Backup type and label.
- Backup start and stop timestamps.
- WAL start and stop segments.
- Database size and backup size.
- Repository backup size.
- Backup-chain references.

## 9. WAL Archiving Validation

Run:

```bash
sudo -u postgres pgbackrest --stanza=pg18-lab check
```

The command completed successfully and reported successful WAL archival in the repository.

## 10. Important Concepts Learned

- A stanza represents a PostgreSQL cluster managed by pgBackRest.
- WAL archiving preserves the transaction log segments required for recovery.
- A full backup provides an independent baseline.
- A differential backup depends on the latest full backup.
- An incremental backup depends on the latest backup and its parent backup chain.
- Backup metadata helps identify dependencies and recovery requirements.