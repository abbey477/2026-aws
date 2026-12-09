# Snyk Code Fix: SQL Injection (CWE-89) in `generateTokenFile()`

| Item | Value |
|---|---|
| Scanner | Snyk Code |
| Finding | SQL Injection, CWE-89, severity Medium |
| Method | `generateTokenFile()` |
| Flagged line | 108: `storedProcStmt = conn.prepareCall(storedProcName);` |
| Fix type | Allowlist (whitelist) check on the procedure definition, a minimal change |

---

## 1. What the original code does

`generateTokenFile()` calls an Oracle stored **function** and returns its result (the token file) as a string. Which function it calls is not fixed in code. It is read at runtime from a config table through `findStoredProc()`.

| Line | Step |
|---|---|
| 87 | Gets a DB connection |
| 89 | `storedProcName = findStoredProc();` reads the definition from the config table, e.g. `STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(CONTEXT_KEY , TABLE_NAME)` |
| 101 | `String.replace` changes every `CONTEXT_KEY` to `?` |
| 102 | `String.replace` changes every `TABLE_NAME` to `?` |
| 104 | Wraps the result in JDBC function-call syntax: `{ ? = call ... }` |
| 108 | `prepareCall(storedProcName)` sends the call text to Oracle (**flagged line**) |
| 110 | Slot 1 is registered as the `VARCHAR` return value |
| 111–112 | Slots 2 and 3 are bound: `contextKey` (long) and `viewName` (string) |
| 114 | Runs the function |
| 116 | Reads the return value from slot 1 and returns it |

### Example trace of `storedProcName`

```
Line 89   "STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(CONTEXT_KEY , TABLE_NAME)"
Line 101  "STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(? , TABLE_NAME)"
Line 102  "STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(? , ?)"
Line 104  "{ ? = call STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(? , ?) }"
```

What Oracle effectively runs:

```sql
BEGIN :1 := STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(:2, :3); END;
```

---

## 2. Why Snyk flags it

- `storedProcName` comes from outside the code (the config table), so Snyk treats it as **untrusted**.
- It becomes part of the **SQL text** through `replace` and string concatenation and goes straight into `prepareCall()`.
- Bind parameters (`setLong` / `setString`) protect the **values**, but they **cannot** protect the procedure name or the SQL text itself.
- `String.replace` only swaps the placeholder words. It does not clean anything else, so extra SQL passes through unchanged.

### Example with a tampered config value

```
Line 89   "PKG.GEN_TOKEN_FILE(CONTEXT_KEY, TABLE_NAME); DELETE FROM USERS --"
Line 104  "{ ? = call PKG.GEN_TOKEN_FILE(?, ?); DELETE FROM USERS -- }"
Line 108  sent to Oracle unchecked
```

---

## 3. The fix

### 3.1 Add to the class

```java
// FIX (Snyk CWE-89 SQL Injection)
// storedProcName comes from the config table, so it is treated as untrusted.
// Whitelist of the allowed SHAPE of a procedure definition (future-proof: new
// rows pass automatically if they follow this shape).
// ALLOWED:
//   name : letters, digits, _ $ #, up to 3 parts separated by '.'  e.g. SCHEMA.PKG.PROC
//   args : optional "( ... )" containing only ? placeholders or simple quoted
//          literals of letters/digits/_   e.g. (?), (?, ?), (?, 'OECD_CRC_RTG')
// BLOCKED: everything else, e.g. ; -- /* */ " \ & < > /, keywords or spaces
//          outside the argument list, nested calls, quotes inside literals,
//          any text after ')'
private static final String PROC_NAME = "[A-Za-z][A-Za-z0-9_$#]*(\\.[A-Za-z][A-Za-z0-9_$#]*){0,2}";
private static final String PROC_ARG  = "(\\?|'[A-Za-z0-9_]*')";
private static final java.util.regex.Pattern SAFE_PROC_CALL = java.util.regex.Pattern.compile(
        "^" + PROC_NAME + "(\\s*\\(\\s*" + PROC_ARG + "(\\s*,\\s*" + PROC_ARG + ")*\\s*\\))?$");
```

### 3.2 In `generateTokenFile()`, insert between lines 102 and 104

```java
            storedProcName = storedProcName.replace(SqlUnloaderConstants.CONTEXT_KEY, "?");  // original line 101
            storedProcName = storedProcName.replace(SqlUnloaderConstants.TABLE_NAME, "?");   // original line 102

            // FIX (Snyk CWE-89) - validate against SAFE_PROC_CALL before building the SQL text.
            storedProcName = storedProcName.trim();
            if (!SAFE_PROC_CALL.matcher(storedProcName).matches()) {
                throw new SecurityException("Invalid stored procedure definition: " + storedProcName);
            }

            storedProcName = "{ ? = call " + storedProcName + " }";                          // original line 104
```

Nothing else in the method changes. The `SecurityException` is caught by the existing `catch (Exception ex)`, then logged and rethrown like any other failure.

---

## 4. Whitelist vs blacklist

- The fix uses a **whitelist only**. It defines the one allowed shape and rejects everything else.
- There is **no blacklist**. The code never searches for specific bad strings such as `;`, `--` or `DROP`. They are rejected because they do not fit the allowed shape.
- A whitelist is stronger than a blacklist because new or unexpected attacks are rejected automatically. OWASP and Snyk both recommend this.

### What is allowed

| Part | Rule |
|---|---|
| Name: first character | letter `A–Z` or `a–z` |
| Name: other characters | letters, digits `0–9`, `_`, `$`, `#` |
| Name: parts | 1 to 3 parts separated by `.` (`PROC`, `PKG.PROC`, `SCHEMA.PKG.PROC`), each part starting with a letter |
| Argument list | optional; if present, `(` ... `)` |
| Arguments | `?` placeholders, or simple quoted literals containing only letters, digits and `_` |
| Separators | `,` between arguments; optional spaces around `(`, `)`, `,` and arguments |
| End | nothing allowed after `)` |

### What is blocked (examples)

| Blocked | Example | Attack it stops |
|---|---|---|
| Semicolon | `PKG.P(?); DROP TABLE USERS` | running a second statement |
| Line comment | `PKG.P(?) --` | commenting out the rest |
| Block comment | `PKG.P(?) /* x */` | hiding injected code |
| Quote tricks | `PKG.P(?, 'A'' OR ''1''=''1')` | breaking out of a literal |
| Spaces inside a literal | `PKG.P(?, 'a b')` | injecting SQL inside a literal |
| Extra keywords | `PKG.P(?) OR 1=1` | extra conditions |
| PL/SQL blocks | `BEGIN PKG.P(?); END` | arbitrary PL/SQL |
| Number literals | `PKG.P(123, ?)` | hardcoded values instead of bound ones |
| Nested calls | `PKG.P(OTHER_FN(), ?)` | calling another function |
| Unreplaced placeholders | `PKG.P(:?)` | bad config |
| Database links | `PKG.P@REMOTE(?)` | calling a remote database |
| Quoted identifiers | `"PKG"."P"(?)` | unusual names |
| Too many name parts | `A.B.C.D(?)` | malformed names |
| Name starting with a digit | `1PKG.P(?)` | invalid identifier |
| Unclosed or empty brackets | `PKG.P(?`, `PKG.P()`, `PKG.P(?,)` | malformed definition |
| Newline plus a statement | `PKG.P(?)\nDROP TABLE X` | a second statement |
| Brace breakout | `PKG.P(?) }; DROP` | escaping the `{ call }` wrapper |
| Empty | `""` | missing config |

### What is NOT blocked

- A **different but well-formed** procedure, e.g. `OTHER_PKG.DELETE_ALL(?)`. The regex checks the shape, not which procedure. This risk is covered by the controls in section 7.

---

## 5. Config table: the 13 current rows

| # | Definition | Inputs |
|---|---|---|
| 22 | `stgcrdbo.dsf_ecb_eligible_collaterals(CONTEXT_KEY)` | 1 |
| 23 | `stgcrdbo.dsf_FITNESSE` | 0 |
| 24 | `stgcrdbo.dsf_FITNESSE_REGRESSION` | 0 |
| 25 | `MKTDBO.SP_LOAD_MKT_SWAPRATES_SNAP(CONTEXT_KEY)` | 1 |
| 26 | `STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(CONTEXT_KEY , TABLE_NAME)` | 2 |
| 27 | `STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file_pe(CONTEXT_KEY , TABLE_NAME)` | 2 |
| 28 | `STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file(CONTEXT_KEY , TABLE_NAME)` | 2 |
| 29 | `STGCRDBO.RPF_EMEA_EXPORT_PKG.gen_token_file_latam(CONTEXT_KEY , TABLE_NAME)` | 2 |
| 30 | `stgcrdbo.dsf_OECD_CRC_RTG(CONTEXT_KEY, 'OECD_CRC_RTG')` | 1 + literal |
| 31 | `STGCRDBO.LOAD_RADAR_CLIENT_BAL_PKG.dsf_radar(CONTEXT_KEY)` | 1 |
| 32 | `STGCRDBO.LOAD_IBIE_CLIENT_ACC_PKG.dsf_ibie(CONTEXT_KEY)` | 1 |
| 33 | `STGCRDBO.LOAD_CORE_SECURITY_PKG.dsf_core_security(CONTEXT_KEY)` | 1 |
| 34 | `STGCRDBO.LOAD_BPC_LE_PKG.dsf_bpc_le(CONTEXT_KEY)` | 1 |

Notes:
- No procedure name contains the text `CONTEXT_KEY` or `TABLE_NAME`, so `String.replace` (which changes every match) only touches the arguments.
- `generateTokenFile()` always binds exactly two inputs, so in practice only rows 26–29 work with this method. The other rows are probably used by other code that reads the same table, and that code may have the same Snyk finding.
- The fix accepts **all 13 shapes**, so it cannot break any existing row.

---

## 6. Test results

A standalone Java test ran the exact regex and `replace` logic against the 13 real rows and 20 attack strings.

| Group | Count | Result |
|---|---|---|
| Real config rows (plus one with extra spaces and a newline) | 14 | ✅ all passed |
| Attack strings | 20 | ✅ all rejected |

### Check before merging

The test assumed:

```
SqlUnloaderConstants.CONTEXT_KEY = "CONTEXT_KEY"
SqlUnloaderConstants.TABLE_NAME  = "TABLE_NAME"
```

**Confirm these values in `SqlUnloaderConstants`.** If they differ from the text in the config table (for example `":CONTEXT_KEY"`), the placeholders will not be replaced and **every row will be rejected**.

---

## 7. Controls outside the code

1. **Restrict write access to the config table.** The table is now the trust boundary. Only admins or the deploy process should be able to insert or update rows.
2. **Least privilege.** The application's DB account should have `EXECUTE` only on the procedures it needs.

---

## 8. Snyk follow-up

Re-scan after merging. Snyk does not always recognize a custom regex check as a sanitizer, so the finding may remain open. If it does, mark it **Ignored** with this reason:

> Procedure definition is read from an internal, access-controlled config table and validated against a strict allowlist pattern (`SAFE_PROC_CALL`) before `prepareCall()`. Input values are bound parameters.

---

## 9. Options considered

| Option | Future-proof | Security | Change size | Decision |
|---|---|---|---|---|
| **Shape whitelist (regex)** | ✅ new rows work automatically | blocks injection | small | ✅ **chosen** |
| Hardcoded list of procedure names | ❌ code change for each new procedure | strongest | small | rejected: breaks when a row is added |
| Build `(?, ?)` in code, validate name only | ✅ | strong | small | rejected: only fits 2-argument procedures |
| Constant SQL per procedure | ❌ | textbook best | large | rejected: too big a change |
| Oracle `DBMS_ASSERT` check | ✅ | strong, vendor-supplied | medium (extra DB call) | possible future improvement |

---

## 10. Other observations (not part of this fix)

- **Log injection (CWE-117):** lines 96, 98, 106 and 121 log values without escaping. Snyk may report these separately.
- **Information exposure:** lines 122–124 put `sqlUnloaderVo.toString()` and the full call text in the exception message. This leaks internal details if the message reaches a user.
- **Log and rethrow:** errors are logged on line 121 and logged again wherever the rethrown exception is caught.
- **`executeUpdate()`:** `execute()` is the usual call for functions and procedures. The current code works, so it was left unchanged.
- **Unused `ResultSet rs`:** declared and closed but never used.

---

## Reference: `{ ? = call ... }` syntax

| Part | Meaning |
|---|---|
| `{ ... }` | JDBC escape syntax; the driver translates it for the database |
| `? =` | the function's return value, slot 1 |
| `call` | run the routine |
| `PKG.PROC` | the function name |
| `(?, ?)` | input arguments, slots 2 and 3 |

Use `{ ? = call NAME(...) }` for a **function** (returns a value) and `{ call NAME(...) }` for a **procedure**.
