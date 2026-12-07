# Central App Logs: Design and Deploy Guide

## 1. The problem

Each app keeps its logs inside its own folder (`/apps/rdr/<app>/log/`).
When an app is redeployed, its folder is replaced, and the log history goes with it.

## 2. The solution

Keep all logs in **one central folder, outside the apps**, and leave a **symlink** (a shortcut) named `log` inside each app.

- Apps keep writing to `log/` as before. No changes to Java (log4j) or shell apps.
- Deploys replace the app folder, but the logs are never touched.

**Before:**
```
/apps/rdr/rdtdataload/
   bin/
   conf/
   lib/
   log/          <- logs inside, lost on redeploy
```

**After:**
```
/apps/rdr/app-central-logs/rdtdataload/    <- logs live here permanently

/apps/rdr/rdtdataload/
   bin/
   conf/
   lib/
   log  ->  /apps/rdr/app-central-logs/rdtdataload
```

## 3. What is a symlink? (simple version)

Imagine a toy box in your bedroom. Mom moves the toys to a big box in the garage and leaves a **sign** in your bedroom: "Toys go to the garage box →".
You still put toys in the same spot, but they end up in the garage. If the bedroom is repainted and cleared out, the toys are safe. Mom just puts a new sign up.

| Story | Computer |
|---|---|
| Bedroom | `/apps/rdr/<app>` |
| The sign | the symlink `log` |
| Garage toy box | `/apps/rdr/app-central-logs/<app>` |
| Toys | log messages |
| Repainting the bedroom | deploying a new release |

A symlink is a **special, tiny file** that holds only an address. Linux follows it automatically: when an app writes to `log/app.log`, the file is actually saved in the central folder. The app never knows.

## 4. File, directory and symlink

| Type | What it is | Toy box story | `ls -l` first letter |
|---|---|---|---|
| File | Holds content (text, logs, code) | A toy | `-` |
| Directory | Holds files and other directories | A box | `d` |
| Symlink | Points to another file or directory | A sign | `l` |

```
-rwxr-xr-x  rdtdataload.sh                                   <- file
drwxr-xr-x  conf                                             <- directory
lrwxrwxrwx  log -> /apps/rdr/app-central-logs/rdtdataload    <- symlink
```

## 5. Working through the symlink

Anything you do **inside** `log/` really happens in the central folder.

| Action | Command | Where it really happens |
|---|---|---|
| Create a file | `touch log/a.log` | `app-central-logs/<app>/a.log` |
| Write to a file | `echo "hello" > log/a.log` | central folder |
| Update (append) | `echo "more" >> log/a.log` | central folder |
| Read a file | `cat log/a.log` | central folder |
| Delete a file | `rm log/a.log` | **deleted from the central folder** |
| Create a folder | `mkdir log/2026` | `app-central-logs/<app>/2026/` |
| List files | `ls log/` | shows the central folder's contents |

**Acting on `log` itself (the exception):**

| Action | Command | What happens |
|---|---|---|
| Remove the sign | `rm log` | Only the symlink is removed. The logs are safe. |
| See where it points | `ls -l log` | `log -> /apps/rdr/app-central-logs/<app>` |

> **Be careful:** `rm log` (no slash) is safe. `rm -rf log/` (with a slash) can go **through** the sign and delete the real logs.

**Don't add the app name after `log/`.** The symlink already points to the app's own folder:

| Command | Really looks at | Works? |
|---|---|---|
| `ls log/` | `app-central-logs/rdtdataload/` | ✅ Yes |
| `ls log/rdtdataload` | `app-central-logs/rdtdataload/rdtdataload` | ❌ No such folder |

## 6. Multiple apps

Each app has its own folder in the central log, and each app's `log` points only to its own folder. Logs never mix.

```
/apps/rdr/app-central-logs/
   adsdataload/
   rdtdataload/
   refods/

/apps/rdr/adsdataload/log  ->  app-central-logs/adsdataload
/apps/rdr/rdtdataload/log  ->  app-central-logs/rdtdataload
/apps/rdr/refods/log       ->  app-central-logs/refods
```

| Command | Shows | Example result |
|---|---|---|
| `ls /apps/rdr/rdtdataload/log/` | Only rdtdataload's logs | `rdtdataload.log`  `rdtdataload.log.2026-12-05` |
| `ls /apps/rdr/app-central-logs/` | The folders for all apps | `adsdataload/`  `rdtdataload/`  `refods/` |
| `ls /apps/rdr/app-central-logs/refods/` | Only refods's logs | `refods.log`  `refods.log.2026-12-05` |
| `ls -l /apps/rdr/rdtdataload/log` | Where the sign points | `log -> /apps/rdr/app-central-logs/rdtdataload` |

*(Log file names are examples; yours depend on log4j or script settings.)*

## 7. Naming

- Central folder: `/apps/rdr/app-central-logs/`
- One subfolder per app, with **exactly the same name** as the app folder.
- All lowercase, no spaces. Dashes are fine (just don't start a name with one). Be consistent.

## 8. Deploy steps (automated)

For each app:

1. Stop the app.
2. Create the central log folder if it doesn't exist.
3. Back up the current app: rename it to `<app>_backup_<timestamp>`.
4. Copy the new release into place.
5. If the new release has a `log` folder, remove it (only if empty), then create the symlink.
6. Start the app.

The same steps work for all 20 apps (17 Java/log4j, 3 shell). Only the app name changes.

**Should the symlink be part of the app package?** No. The symlink belongs to the server setup, not the app code. The deploy script creates it every time.

**Why remove `log` before creating the symlink?** If the release has a real `log/` folder, `ln -s` puts the symlink *inside* it instead of replacing it:

```
Without removing:  rdtdataload/log/rdtdataload -> app-central-logs/...   (wrong)
With removing:     rdtdataload/log -> app-central-logs/rdtdataload       (right)
```

The script uses `rmdir`, which **only deletes empty folders**. If the folder has files, `rmdir` fails and the script stops. Nothing is lost.

## 9. The deploy script: `app-deploy.sh`

**Usage:**
```
./app-deploy.sh <app> <new-release-folder>
./app-deploy.sh rdtdataload /tmp/rdtdataload-new
```

```bash
#!/usr/bin/env bash
#
# app-deploy.sh - Deploy an app and keep its logs in a central folder.
#
# Usage:   ./app-deploy.sh <app> <new-release-folder>
# Example: ./app-deploy.sh rdtdataload /tmp/rdtdataload-new
#
# Result:
#   /apps/rdr/<app>/log  ->  /apps/rdr/app-central-logs/<app>/
#
# Note: stop the app before running this script.

# Stop on any error (-e), on unset variables (-u), and on failed pipes.
set -euo pipefail

# ---- Settings ----
BASE_DIR="/apps/rdr"                    # where all apps live
LOG_ROOT="$BASE_DIR/app-central-logs"   # where all app logs live

# ---- Inputs ----
APP="$1"                    # app name, e.g. rdtdataload
NEW_RELEASE="$2"            # folder with the new version of the app
APP_DIR="$BASE_DIR/$APP"    # e.g. /apps/rdr/rdtdataload
LOG_DIR="$LOG_ROOT/$APP"    # e.g. /apps/rdr/app-central-logs/rdtdataload

# Step 1: Create the central log folder (only the first time).
# The logs live here permanently and are never touched by deploys.
create_log_dir() {
    if [[ ! -d "$LOG_DIR" ]]; then
        mkdir -p "$LOG_DIR"
        echo "Created log folder: $LOG_DIR"
    else
        echo "Log folder already exists: $LOG_DIR"
    fi
}

# Step 2: Back up the current app by renaming it with a timestamp,
# e.g. rdtdataload_backup_20261206_223500.
# Skipped on the very first deploy, when there is nothing to back up.
backup_app() {
    if [[ -d "$APP_DIR" ]]; then
        local backup="${APP_DIR}_backup_$(date +%Y%m%d_%H%M%S)"
        mv "$APP_DIR" "$backup"
        echo "Backed up to: $backup"
    fi
}

# Step 3: Copy the new release into place.
deploy_app() {
    cp -a "$NEW_RELEASE" "$APP_DIR"
    echo "Deployed new release to: $APP_DIR"
}

# Step 4: Point <app>/log to the central log folder.
create_symlink() {
    local log_path="$APP_DIR/log"

    # If the new release has a 'log' folder, remove it so the symlink
    # can take its place.
    # Safe: 'rmdir' only deletes EMPTY folders. If it has files,
    # rmdir fails and the script stops. Nothing is lost.
    if [[ -d "$log_path" ]]; then
        rmdir "$log_path"
        echo "Removed empty log folder: $log_path"
    fi

    ln -s "$LOG_DIR" "$APP_DIR/log"
    echo "Symlink: $APP_DIR/log -> $LOG_DIR"
}

main() {
    create_log_dir
    backup_app
    deploy_app
    create_symlink
    echo "Done."
}

main
```

## 10. Things the script does not do (yet)

- **Start or stop the app.** Stop it before running the script, and start it afterwards.
- **Delete old backups.** `<app>_backup_<timestamp>` folders build up over time; clean them up periodically.
- **Clean up old logs.** For the 17 Java apps, log4j can do this (for example, "new file each day, keep 30 days"). For the 3 shell apps, use Linux `logrotate`.

## 11. Things to check

- **log4j version:** look in each Java app's `lib/` folder. `log4j-1.2.x.jar` is old and unsupported; `log4j-core-2.x.jar` older than 2.17 has the "Log4Shell" security issue.
- **Permissions:** each app's central log folder must be writable by the user that app runs as.
- **Disk space:** the central log folder will grow; make sure there's room.
