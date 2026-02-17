### Pluggable Database (PDB) Management & Oracle Enterprise Manager (OEM)
**Student:** SHUKURU JOSUE AMEN **ID:** 28973  **Oracle Version:** 21c


## 🔍 Overview

This repository documents the complete steps for:

1. **Creating** Oracle Pluggable Database (PDB)
2. **Verifying** its existence using SQL queries
3. **Deleting** the PDB completely (including all datafiles from disk)
4. **Confirming** the PDB no longer exists
5. **Configuring and accessing** Oracle Enterprise Manager (OEM / EM Express)

> All tasks performed on **Oracle Database 21c** via SQL\*Plus connected as `SYSDBA`.

| Field | Value |
|---|---|
| 👤 Student | SH |
| 🆔 Student ID | 28973 |
| 🗄️ Oracle Version | Oracle 21c |
| 📦 PDB Name |`sh_pdb_28973` and `sh_to_delete_pdb_28973` |
| 🔐 Connected As | SYSDBA |

---

## 🟢 Task 2 — Create Temporary PDB

### Step 1: Connect to CDB as SYSDBA

Connect to the **Container Database (CDB)** with SYSDBA privileges, then verify you're in `CDB$ROOT`:

```sql
-- Connect to Oracle as SYSDBA
sqlplus / as sysdba

-- Verify current container
SHOW CON_NAME;
```

**Expected output:**
```
CON_NAME
------------------------------
CDB$ROOT
```

---

### Step 2: Create the PDB

Create the temporary PDB using the seed database (`PDB$SEED`) as the template:

```sql
CREATE PLUGGABLE DATABASE sh_to_delete_pdb_28973
  ADMIN USER pdb_admin IDENTIFIED BY Oracle123
  FILE_NAME_CONVERT = ('/pdbseed/', '/sh_to_delete_pdb_28973/');
```

**Expected output:**
```
Pluggable database created.
```

> 📸 **SCREENSHOT #1** — Capture the `CREATE PLUGGABLE DATABASE` command and the success message.

---

### Step 3: Open & Verify PDB Exists

Open the newly created PDB, then confirm it appears in the database list:

```sql
-- Open the PDB
ALTER PLUGGABLE DATABASE sh_to_delete_pdb_28973 OPEN;

-- Verify: List all PDBs
SHOW PDBS;
```

**Expected output (SHOW PDBS):**
```
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
         2 PDB$SEED                       READ ONLY  NO
         3 SH_TO_DELETE_PDB_28973         READ WRITE NO
```

```sql
-- Detailed verification via DBA_PDBS
SELECT pdb_id, pdb_name, status, open_mode
FROM   dba_pdbs
WHERE  pdb_name = 'SH_TO_DELETE_PDB_28973';

-- Verification via V$PDBS
SELECT con_id, name, open_mode, restricted
FROM   v$pdbs
WHERE  name = 'SH_TO_DELETE_PDB_28973';
```

> 📸 **SCREENSHOT #2** — Capture `SHOW PDBS` output with `SH_TO_DELETE_PDB_28973` listed.

> 📸 **SCREENSHOT #3** — Capture the `SELECT` query results showing PDB details and status.

---

## 🔴 Task 2 — Delete Temporary PDB

### Step 4: Close the PDB

> ⚠️ **Important:** A PDB **must be closed** before it can be dropped.

```sql
-- Close the PDB
ALTER PLUGGABLE DATABASE sh_to_delete_pdb_28973 CLOSE IMMEDIATE;

-- Verify it is closed
SHOW PDBS;
```

**Expected output:**
```
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
         3 SH_TO_DELETE_PDB_28973         MOUNTED
```

---

### Step 5: Drop the PDB Including Datafiles

Permanently delete the PDB and **all associated datafiles** from disk:

```sql
DROP PLUGGABLE DATABASE sh_to_delete_pdb_28973 INCLUDING DATAFILES;
```

**Expected output:**
```
Pluggable database dropped.
```

> 📸 **SCREENSHOT #4** — Capture the `DROP PLUGGABLE DATABASE` command and success message.

---

### Step 6: Confirm Deletion

Verify the PDB **no longer exists** in the system:

```sql
-- Should NOT show sh_to_delete_pdb_28973 anymore
SHOW PDBS;

-- Should return: no rows selected
SELECT pdb_name, status
FROM   dba_pdbs
WHERE  pdb_name = 'SH_TO_DELETE_PDB_28973';
```

**Expected output:**
```
no rows selected
```

> 📸 **SCREENSHOT #5** — Capture `SHOW PDBS` output — `SH_TO_DELETE_PDB_28973` must be **absent**.

> 📸 **SCREENSHOT #6** — Capture the query returning **`no rows selected`**.

---

## 🖥️ Task 3 — Oracle Enterprise Manager (OEM)

### Configure EM Express

Oracle 21c includes **EM Express** as the built-in browser-based management interface.

#### Step 1 — Check and Set the HTTPS Port

```sql
-- Check current port (0 means not yet configured)
SELECT dbms_xdb_config.gethttpsport() FROM dual;

-- Set port to 5500
EXEC dbms_xdb_config.sethttpsport(5500);

-- Confirm port is now active
SELECT dbms_xdb_config.gethttpsport() FROM dual;
```

**Expected output:**
```
DBMS_XDB_CONFIG.GETHTTPSPORT()
------------------------------
                          5500
```

---

### Access OEM Dashboard

Open your browser and navigate to:

```
https://localhost:5500/em
```

Login with:

| Field | Value |
|---|---|
| Username | `SYS` or `SYSTEM` |
| Password | Your database password |
| Container Name | *(leave blank — defaults to CDB$ROOT)* |
| Connect As | `SYSDBA` |

> ⚠️ If you see a **certificate warning**, this is normal (self-signed cert).
> Click **Advanced → Proceed to site** (Chrome) or **Accept the Risk** (Firefox).

> 📸 **SCREENSHOT #7** — Capture the EM Express **login page** with the full URL visible in the browser address bar.

---

### View Completed PDB Tasks in OEM

Once logged in, navigate to these sections to show your completed PDB work:

| Navigation Path | What It Shows |
|---|---|
| **Configuration → Pluggable Databases** | Current PDBs — absence of `sh_to_delete_pdb_28973` proves deletion ✅ |
| **Performance → Alert Log** | Search for `sh_to_delete_pdb_28973` — shows CREATE and DROP entries with timestamps |
| **Storage → Jobs** | Recent DDL activity log |

You can also run this SQL audit query to confirm the completed operations:

```sql
-- View audit trail of PDB operations
SELECT os_username, username, action_name, obj_name, timestamp
FROM   dba_audit_trail
WHERE  obj_name = 'SH_TO_DELETE_PDB_28973'
ORDER  BY timestamp;
```

> 📸 **SCREENSHOT #8** — Capture the OEM **Dashboard** showing:
> - ✅ Your **username** visible (top-right corner)
> - ✅ **Database name** visible
> - ✅ **PDB section** (Pluggable Databases panel)
> - ✅ Oracle environment overview

---

## 📸 Screenshot Evidence Checklist

| # | Task | When to Capture | What Must Be Visible |
|---|---|---|---|
| **1** | PDB Creation | After `CREATE PLUGGABLE DATABASE` | Command + `Pluggable database created.` |
| **2** | Verify Exists #1 | After `SHOW PDBS` | `SH_TO_DELETE_PDB_28973` listed with `READ WRITE` |
| **3** | Verify Exists #2 | After `SELECT` query | PDB details, status = NORMAL |
| **4** | PDB Deletion | After `DROP PLUGGABLE DATABASE` | Command + `Pluggable database dropped.` |
| **5** | Confirm Deleted #1 | After `SHOW PDBS` | `SH_TO_DELETE_PDB_28973` **NOT listed** |
| **6** | Confirm Deleted #2 | After `SELECT` query | `no rows selected` message |
| **7** | OEM Login | In browser | URL bar + EM Express login page |
| **8** | OEM Dashboard | After logging in | Username + database name + PDB panel |


