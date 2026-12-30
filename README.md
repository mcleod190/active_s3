# active_s3

Nightly backup of a PostgreSQL replica running in Docker to S3-compatible storage (Ceph).

| File | Purpose |
|---|---|
| `.backup` | Dumps the database, uploads the dump to S3, deletes old backups |
| `load_to_s3.py` | S3 command-line client: upload, download, list, delete |
| `.env` | Settings and credentials (not in git, see `.env_sample`) |

`.backup` does the following:

1. Pauses WAL replay on the replica and runs `pg_dump`. Replay resumes when the dump ends or fails.
2. Uploads the `.dump` and the `pg_dump` log (`.log`) to S3, then removes the local files. If the upload fails, the local files are kept.
3. Deletes old backups from S3, keeping the newest `BACKUP_KEEP`. This step runs only after a successful upload.

## Requirements

- Linux with Docker, cron and `flock`
- Python 3.10+ with the `venv` module (`python3-venv` package on Debian/Ubuntu)
- PostgreSQL 16+ in the container (needed for `zstd` dumps), running as a **replica**: the script fails on a primary
- An S3 key that can list, write and delete objects in the bucket
- Free disk space for one compressed dump

## Installation

### 1. Create the user

```bash
sudo useradd --create-home --shell /bin/bash pgbackup
sudo usermod -aG docker pgbackup
```

The user has no password, so nobody can log in with one. Switch to it with `sudo -iu pgbackup`.

> **Warning:** membership in the `docker` group is equivalent to root access on the host. Do not use this account for anything else.

### 2. Install the files

Run as your own user:

```bash
git clone git@github.com:mcleod190/active_s3.git
cd active_s3

sudo install -d -o pgbackup -g pgbackup -m 700 /home/pgbackup/backup
sudo install -o pgbackup -g pgbackup -m 700 .backup /home/pgbackup/backup/
sudo install -o pgbackup -g pgbackup -m 600 load_to_s3.py requirements.txt /home/pgbackup/backup/

# First installation only: this overwrites an existing .env
sudo install -o pgbackup -g pgbackup -m 600 .env_sample /home/pgbackup/backup/.env
```

To update later, run `git pull` and repeat the two commands that copy `.backup`, `load_to_s3.py` and `requirements.txt`.

### 3. Create the virtual environment

Run as `pgbackup` (`sudo -iu pgbackup`):

```bash
cd ~/backup
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
chmod -R u=rwX,go= .venv
```

### 4. Fill in the settings

Edit `/home/pgbackup/backup/.env`:

| Variable | Description |
|---|---|
| `ENDPOINT_URL` | S3 endpoint URL |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 credentials |
| `S3_BUCKET` | Bucket for backups |
| `BASE_DIR` | Installation directory: `/home/pgbackup/backup` |
| `PYTHON_BIN`, `SCRIPT_PATH` | Derived from `BASE_DIR`, normally left as is |
| `C` | PostgreSQL container name |
| `DB` | Database name |
| `F` | Backup path without extension. Must end with `$(date +%F)`, e.g. `/home/pgbackup/backup/billing_by_$(date +%F)` |
| `BACKUP_KEEP` | Number of backups to keep in S3. Empty means keep all |

`F` is also the object name in S3. It contains only the date, so a second run on the same day overwrites that day's backup. If you change `F`, backups with the old name are no longer cleaned up.

### Permissions

| Path | Mode | Why |
|---|---|---|
| `backup/` | `700` | Dumps are written here |
| `.env` | `600` | Contains the S3 keys |
| `.backup` | `700` | Must be executable |
| `load_to_s3.py` | `600` | Read by Python, not executed directly |
| `.venv/` | `u=rwX,go=` | Directories and executables get `700`, other files `600` |

Do not run `chmod -R 600 .venv`. Without the `x` bit, directories cannot be entered and Python cannot start. The capital `X` in `u=rwX` keeps that bit only where it is needed.

## First run

Run it by hand as `pgbackup` before setting up cron:

```bash
cd ~/backup
./.backup; echo "exit=$?"
```

> **Warning:** this run already deletes backups beyond `BACKUP_KEEP`. If the bucket holds older backups you need, leave `BACKUP_KEEP` empty at first.

`exit=0` means everything succeeded.

## Cron

Open the crontab of the `pgbackup` user:

```bash
sudo crontab -u pgbackup -e
```

Add a daily run at 03:00 server time:

```cron
PATH=/usr/local/bin:/usr/bin:/bin

0 3 * * * cd /home/pgbackup/backup && umask 077 && flock -n .lock ./.backup >> backup.log 2>&1
```

- `cd` is required: the script reads `.env` from the current directory.
- `umask 077` makes dumps readable only by `pgbackup`.
- `flock -n` skips the run if the previous one is still going.

Check the result the next day:

```bash
sudo tail -n 20 /home/pgbackup/backup/backup.log
```

The output goes to `backup.log`, so cron does not email about failures. The file is not rotated automatically.

## S3 client

Run from `/home/pgbackup/backup` as `pgbackup`:

```bash
# List buckets
.venv/bin/python load_to_s3.py --list

# List files, optionally by prefix
.venv/bin/python load_to_s3.py --list-files -b BUCKET -p /home/pgbackup/backup/billing_by_

# Upload
.venv/bin/python load_to_s3.py -b BUCKET -f FILE

# Download
.venv/bin/python load_to_s3.py --download -b BUCKET -f KEY -o LOCAL_FILE

# Delete one file
.venv/bin/python load_to_s3.py --delete -b BUCKET -f KEY

# Delete old backups, keeping the newest 7
.venv/bin/python load_to_s3.py --delete-old -b BUCKET -p /home/pgbackup/backup/billing_by_ -k 7
```

The object key is the full path the file was uploaded from, including the leading `/`. Deletion does not ask for confirmation.

`--delete-old` only touches objects named exactly `<prefix>YYYY-MM-DD.dump` or `.log`.

## Restore

Download the dump, then restore it into a new database on a **primary** server, since a replica is read-only:

```bash
.venv/bin/python load_to_s3.py --download -b BUCKET \
    -f /home/pgbackup/backup/billing_by_2026-01-31.dump -o restore.dump

docker exec PRIMARY_CONTAINER createdb -U postgres restored
docker exec -i PRIMARY_CONTAINER pg_restore -U postgres -d restored < restore.dump
```

The dump covers one database. Roles are not included and must already exist on the target server.

## Troubleshooting

| Problem | What to do |
|---|---|
| `permission denied` on the Docker socket | Check that `id pgbackup` lists the `docker` group, then log in again |
| `Permission denied` for `.venv/bin/python` | Run `chmod -R u=rwX,go= .venv`. If the `x` bits are already lost, recreate `.venv` |
| `pg_dump failed` | See the `.log` file next to the dump |
| `S3 upload failed` | The dump stays in the backup directory. Upload it by hand or delete it |
| `old backups cleanup failed` | The new backup is in S3. Check the key's delete permission and `BACKUP_KEEP` |
| Replica lags after the script was killed (`kill -9`, reboot) | WAL replay may still be paused, see below |

```bash
docker exec CONTAINER psql -U postgres -c "select pg_wal_replay_resume()"
```
