# Restic Backup and Restore Test Plan

This is a simple plan for testing that our PostgreSQL, MariaDB and volume data can be backed up with Restic and, more importantly, restored again. A backup nobody has ever restored is just a hope, so the main point of this document is the restore drill and the evidence we keep from it.

It is written so it can be followed without live access to the production servers. Everything in the restore part happens on a throwaway machine or scratch containers.

A note on placeholders: anything in `<angle brackets>` (container names, paths, users, repository location) needs to be replaced with the real value from the ops team. Please don't put real passwords, repo keys or `.env` files into this repository, even as examples.

---

## 1. Before you start

You will need:

- Restic installed on the machine doing the backup and on the restore machine. Run `restic version` and keep the output.
- A Restic repository. Where it lives (local disk, SFTP, S3-compatible storage) is something the team needs to confirm.
- The repository password, kept in a secrets manager or a protected file, never typed into a committed file.
- A separate restore target, such as a test VM or scratch containers. We never restore over production for a drill.
- Two people: one who runs the drill and one who reviews the evidence.

Set the repository details in your shell, not in a file that gets committed:

```bash
export RESTIC_REPOSITORY="<repo-url-or-path>"
export RESTIC_PASSWORD_FILE="/secure/path/restic-pass"
```

Before taking the backup, create a "canary" record: a small, recognisable row in one table of each database and a small marker file in the volume (for example a file containing today's date). After the restore we look for these. If the canary is there, we know we restored the data from after the marker was created, not something old.

---

## 2. Taking the backups

### 2.1 First-time setup

```bash
restic init
restic snapshots
```

The second command should show an empty list on a fresh repository.

### 2.2 PostgreSQL

We take a logical dump first and let Restic back up the dump file. Copying a live database directory can give you a backup that looks fine and won't start.

```bash
mkdir -p /backup/staging/postgres
docker exec <postgres-container> pg_dumpall -U <db-user> \
  > /backup/staging/postgres/pg_dumpall_$(date +%F).sql

restic backup /backup/staging/postgres --tag postgres --tag drill
```

### 2.3 MariaDB

Same idea. `--single-transaction` keeps the dump consistent for InnoDB tables without locking everything.

```bash
mkdir -p /backup/staging/mariadb
docker exec <mariadb-container> mariadb-dump --all-databases --single-transaction \
  -u <db-user> -p"$MARIADB_PASSWORD" \
  > /backup/staging/mariadb/mariadb_all_$(date +%F).sql

restic backup /backup/staging/mariadb --tag mariadb --tag drill
```

On older images the command may be called `mysqldump` instead of `mariadb-dump`.

### 2.4 Volume data

```bash
restic backup /var/lib/docker/volumes/<volume-name>/_data --tag volumes --tag drill
```

If the service writes to the volume constantly (uploads, logs, a database engine), stop it briefly or pause writes first, otherwise the copy can be inconsistent.

### 2.5 Check the repository

```bash
restic snapshots
restic check
restic check --read-data-subset=10%
restic stats latest
```

`restic check` makes sure the repository structure is sound. The `--read-data-subset` option actually reads a slice of the stored data, which catches problems the basic check can miss. Run it with a different percentage each time if you want to cover more over time.

---

## 3. The restore drill

Do this on the restore target only.

### 3.1 Pull the data out of Restic

```bash
restic snapshots --tag drill

restic restore latest --tag postgres --target /restore/postgres
restic restore latest --tag mariadb  --target /restore/mariadb
restic restore latest --tag volumes  --target /restore/volumes
```

Write down the time you started and the time the last restore finished. That gives us a real recovery time instead of a guess.

### 3.2 Load the databases into scratch instances

```bash
# PostgreSQL
docker exec -i <scratch-postgres> psql -U <db-user> \
  < /restore/postgres/<path-to>/pg_dumpall_<date>.sql

# MariaDB
docker exec -i <scratch-mariadb> mariadb -u <db-user> -p"$MARIADB_PASSWORD" \
  < /restore/mariadb/<path-to>/mariadb_all_<date>.sql
```

Restic keeps the original folder structure under the target, so the dump files will be a few directories deep. Use `find /restore -name "*.sql"` if you can't spot them.

### 3.3 Check that the data is really there

Tick these off as you go:

- [ ] Volume: file count and total size roughly match the source (`find <dir> -type f | wc -l` and `du -sh <dir>`).
- [ ] Volume: SHA-256 checksums of a handful of files match the originals (`sha256sum`).
- [ ] PostgreSQL: `\l` lists the databases we expect.
- [ ] PostgreSQL: `SELECT count(*)` on two or three important tables matches the source.
- [ ] MariaDB: `SHOW DATABASES;` lists what we expect.
- [ ] MariaDB: row counts on two or three important tables match the source.
- [ ] The canary records and the canary file are present.
- [ ] If the application can run against the restored data, it starts and a basic smoke test works (login, load a page, read a record).

Row counts can differ slightly if the source kept receiving writes after the backup. That's fine, but write the difference down and explain it rather than ignoring it.

---

## 4. What evidence to keep

Put the evidence in a folder named after the drill date, for example `evidence/2026-12-05-drill/`. Before saving anything, remove passwords, tokens, and any real customer data from logs and screenshots.

| # | Evidence | How |
|---|----------|-----|
| 1 | Restic version and repository location (credentials removed) | Log |
| 2 | Output of each backup command: Postgres, MariaDB, volumes | Log with timestamps |
| 3 | `restic snapshots` showing the tagged snapshots | Screenshot or log |
| 4 | Output of `restic check` and the `--read-data-subset` run | Log |
| 5 | Output of each restore command | Log |
| 6 | Database listings and row counts, source versus restored | Screenshot or log |
| 7 | Checksum comparison for the sampled files | Log |
| 8 | Canary record and canary file found after restore | Screenshot |
| 9 | Restore start and end time | Short note |
| 10 | Age of the snapshot we restored | Short note |

Items 9 and 10 give us the observed recovery time (how long a restore takes) and the observed data loss window (how old the newest backup was). Those two numbers are the ones management will actually ask about.

An easy way to capture logs with timestamps is to run commands through `tee`:

```bash
restic snapshots 2>&1 | tee evidence/03-snapshots.log
```

---

## 5. Drill result sheet

Fill this in at the end and commit it with the evidence.

- Date:
- Run by / reviewed by:
- Snapshot IDs restored:
- Restore duration:
- Age of data at snapshot time:
- Result (pass / fail / partial):
- Problems found:
- Follow-up actions and who owns them:

---

## 6. When does the drill count as a pass?

All of the following must be true:

1. `restic check` finishes without errors.
2. PostgreSQL, MariaDB and the volume data all restore on the isolated target.
3. The checks in section 3.3 match the source, or any difference is explained.
4. The canary data is present.
5. The evidence from section 4 is saved.

If any of these fails, the drill is a fail, and we open an issue describing what broke before anyone calls the backups "working".

---

## 7. Clean up and what comes next

- [ ] Delete the scratch containers and the restored data once the evidence is saved.
- [ ] Remove the dump files from `/backup/staging`.
- [ ] Agree on a retention policy. A common starting point is `restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune`, but the numbers should be decided by the team and by how much storage we have.
- [ ] Put the next drill in the calendar. Quarterly is reasonable, plus one after any big infrastructure change.
- [ ] Turn every problem from the result sheet into a GitHub issue.
