# backtrail

A POSIX-compliant shell script for performing incremental backups using rsync with support for both local and remote repositories.

## Synopsis

```sh
backtrail [-h] [-n] -r REPO SOURCE
```

## Description

`backtrail` creates incremental backups by leveraging rsync's hard-linking capabilities. Each backup is stored in a timestamped directory, while unchanged files are hard-linked to previous versions, saving disk space while maintaining separate snapshots.

## Options

- `-h` - Show help message
- `-n` - Dry-run mode (perform backup but don't delete old snapshots)
- `-r REPO` - Specify backup repository location (local path or SSH URL)
- `SOURCE` - Directory to back up

## How It Works

1. Creates timestamped backup directories. Timestamps use format the
   `YYYYMMDD-HHMMSS` (e.g., `20251221-143022`).
2. Uses rsync to copy files from SOURCE to the new backup directory.
3. First backup copies all files; subsequent backups only copy changes.
4. Hard-links unchanged files to the most recent backup.
5. Only modified or new files consume additional disk space

### Repository Structure

```
repo/
├── snapshot-20251220-120000/
├── snapshot-20251221-080000/
└── last  # Link to the most recent backup 
```

## Requirements

- POSIX-compliant shell (`/bin/sh`)
- `rsync` installed on both local and remote systems (if using SSH)
- SSH access configured (if using remote repositories)
- Sufficient permissions to read SOURCE and write to REPO

## Usage Examples

### Local Backup

```sh
# Backup to local repository
backtrail -r /mnt/backup/repo /home/user/documents
```

### Remote Backup via SSH

```sh
# Using default SSH port (22)
backtrail -r ssh://user@backup.example.com:/backups/repo /home/user/documents

# Using custom SSH port
backtrail -r ssh://user@backup.example.com:2222:/backups/repo /home/user/documents

# Dry-run mode (test without deleting old backups)
backtrail -n -r ssh://user@backup.example.com:/backups/repo /home/user/documents
```

#### SSH Configuration

For passwordless backups, configure SSH key authentication:

```sh
ssh-keygen -t ed25519
ssh-copy-id user@backup.example.com
```
