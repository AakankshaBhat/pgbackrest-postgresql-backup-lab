# PostgreSQL Backup and Recovery with pgBackRest

## Project Overview

This project demonstrates PostgreSQL backup management using **pgBackRest**(an open-source backup and recovery solution for PostgreSQL.)
The lab focuses on configuring pgBackRest, enabling PostgreSQL WAL archiving, implementing different backup types, inspecting backup chains, and validating repository retention behaviour.
The implementation uses PostgreSQL 18 on Ubuntu Server with a local filesystem-based backup repository.

> **Project status:** Phase 1 — Backup, WAL Archiving and Retention: Implemented and tested.  
> Phase 2 — Restore, Point-in-Time Recovery (PITR) and Recovery Validation: Planned.

## Objectives

- Understand pgBackRest architecture and configuration.
- Configure a dedicated backup repository.
- Create and validate a PostgreSQL backup stanza.
- Enable continuous WAL archiving.
- Implement full, differential and incremental backups.
- Inspect backup metadata and dependencies.
- Configure and test backup retention.
- Understand how expired backup sets and associated WAL files are managed.

## Technology Stack

| Component | Technology |
|---|---|
| Operating System | Ubuntu Server 26.04.1 LTS |
| Database | PostgreSQL 18.6 |
| Backup Tool | pgBackRest 2.58.0 |
| Backup Repository | Local filesystem |
| Repository Path | `/var/lib/pgbackrest` |
| Database Data Directory | `/var/lib/postgresql/18/main` |
| PostgreSQL Port | 5432 |
| Database Cluster | 18/main |

## Environment Configuration

### PostgreSQL

- Version: PostgreSQL 18.6
- Cluster: `18/main`
- Data directory: `/var/lib/postgresql/18/main`
- Port: `5432`
- WAL level: `replica`
- Archive mode: `on`

##Detailed Documentation

- [Backup and WAL Archiving](docs/backup-and-wal-archiving.md)
- [Retention Policy](docs/retention-policy.md)
- [Example Configuration](config/pgbackrest.conf.example)

## Key Learnings

Through this implementation, I gained hands-on experience with:

- pgBackRest installation and configuration.
- Stanza creation and validation.
- PostgreSQL WAL archiving.
- Full, differential and incremental backup operations.
- Backup-chain dependencies.
- Backup metadata inspection.
- Full-backup retention configuration.
- Automatic expiration of dependent backup sets and obsolete WAL archives.

## Current Limitations

- The lab uses a local filesystem repository rather than remote object storage.
- Only one PostgreSQL instance is configured.
- High availability and remote disaster recovery are outside the current implementation scope.

## Planned Enhancements

- Restore PostgreSQL from a pgBackRest backup.
- Perform point-in-time recovery (PITR).
- Validate recovered database contents.
- Test recovery scenarios and troubleshooting procedures.