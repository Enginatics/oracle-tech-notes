# Enterprise Command Center: upgrading the framework from V13 to V16

| | |
|---|---|
| Tested with | ECC Framework V13 to V16 (October 2026 RUP), WebLogic 14.1.2 with the October 2026 stack patch bundle, Oracle Linux 7.6 (later moved to 9.9), single ECC node without TLS; EBS 12.2.15, R12.AD.C.Delta.18 / R12.TXK.C.Delta.18, R12.ATG_PF.C.Delta.14, Classic Technology Stack, Oracle Database 19.33 |
| Last reviewed | 2026-12-22 |
| Oracle references | KA980 *Installing Oracle Enterprise Command Center Framework, Release 12.2 (Latest Version)*; KB587721 *Enterprise Command Center (ECC) ECCRUNDL: ECC Run Data Load Errors During Full Load*; KB535729 *R12: ECC : GL : While Opening General Ledger Command Center Getting Error "400 Bad Request"*; KB599916 *Inventory Enterprise Command Center (ECC) Invalid Objects INV_ECC_RESERVATIONS_INCR_V, INV_ECC_RESERVATIONS_V* |

## Summary

Oracle Enterprise Command Center (ECC) runs on its own WebLogic domain next to EBS, and its upgrade has two halves: the framework on the ECC server, and a set of patches on EBS. Neither took us long. Most of the work came afterwards, in the full data loads.

We upgraded a single-node ECC installation in December 2026. It serves an EBS demo environment with Oracle's Vision data, and we loaded every command center, not just a few. The EBS patches went to a clone first. This note covers the order of work, the timings and the problems. KA980 has the authoritative steps, and its patch numbers change often, so read the current version just before you start.

## Before you start

- **Plan for the data loads, not the upgrade.** The framework was back up within an hour, but a dashboard shows nothing until its full load has finished. From V13 or earlier, all data must be loaded again.
- **Check the memory of the ECC server.** V13 ran on 8 GB with a 2 GB heap for the managed server. For the V16 full loads that heap was too small (see [Managed server out of memory](#managed-server-out-of-memory-during-the-loads)). We needed a 4 GB heap on a 12 GB server for about 4 GB of data. Oracle's sizing formula in KA980 gives more than that.
- **Check disk space.** With the V16 files staged and the copies of the old middleware and data that the upgrade keeps, we used about 23 GB on top of the running installation. The backup is extra: 14 GB in our case, kept on another machine.
- **Pilot the EBS patches on a clone.** The clone does not need an ECC server for this. It shows missing prerequisites, tablespace growth and timings.
- **Save the settings the upgrade may rewrite**: the WebLogic connection filter rules in `config.xml`, the heap sizes in `startWebLogic.sh`, and `EccConfig.properties`.
- **List your load programs** with their parameters and responsibilities. You will need the list for the full loads.
- **Know your way back.** We took a VM snapshot of the ECC server, a copy of `$ECC_BASE/Oracle` and an export of the `ECC` schema. The schema is in the EBS database, so a snapshot of the ECC server alone is not enough.

## Steps

### 1. Upgrade the framework

Export the `ECC` schema and copy `$ECC_BASE/Oracle` with ECC stopped, then start ECC again: the upgrade expects it to be running, with no data load in progress.

After extracting the quick install package, we ran three scripts for a single node:

```bash
sh migrateEccCollections.sh
sh upgradeSchema.sh
sh upgrade.sh
```

KA980 lists a fourth script, `solrUpgrade.sh`, only for upgrades from V14 or V15.

- `upgradeSchema.sh` printed ORA-00955, ORA-01430, ORA-01442, ORA-00904 and ORA-00001. Its scripts run again over objects that V13 already had. In our case the errors were harmless: the script ended with exit code 0, and the schema was at 16.0.0.
- The scripts accept their answers on standard input, so they can run without typing passwords on a command line.

### 2. Check what the upgrade rewrote

- **Connection filter**: `upgrade.sh` generates the rules again. It included the EBS server but dropped the rule we had added for our monitoring server. Add your own rules back before the final `deny` rules. If the EBS application tier itself is missing, EBS users get errors instead of dashboards; that happened to us in an earlier upgrade.
- **Heap**: `upgrade.sh` writes the heap from `MANAGED_HEAP_USER_MEM` in `EccConfig.properties` into `startWebLogic.sh`. Set the property as well as the script, otherwise the next upgrade reverts your change.

### 3. Patch WebLogic

V16 brings WebLogic 14.1.2, which needs its own Critical Patch Update. We applied the stack patch bundle with ECC stopped. Its precheck failed at first, see [below](#weblogic-stack-patch-bundle-fails-its-precheck).

### 4. Use a dedicated EBS user for the data sources

ECC connects to EBS as an EBS user with the role `UMX|APPS_SCHEMA_CONNECT`. Ours was a shared login that people also used interactively. The upgrade is a good moment to change that:

1. Set `EBS_ECC_USER` in `EccConfig.properties` and update the environment file as KA980 describes.
2. Recreate the data sources with option 4 of `envSetup.sh`. It creates the EBS user if it does not exist.
3. Restart the managed server, then end-date the role for the old user.

### 5. Apply the EBS patches

An ordinary online patching cycle: 35 patches in our case.

- Apply the ATG, adapter and product family patches in the order KA980 gives, unmerged. We merged the remaining product-specific and online help patches into one `adop` call, which took 10 minutes for 27 patches.
- Skip patches meant for other EBS releases, and check each patch on My Oracle Support shortly before the upgrade: one from the list had become obsolete.
- Watch the free space in `APPS_TS_TX_DATA` and `APPS_TS_TX_IDX`. On the clone the data tablespace went past our 94% alert threshold during the apply phase, so we added datafiles on the second environment beforehand.
- If you sign JAR files with your own certificate, sign the patched ones before cutover. For us it was five.
- ECC keeps database sessions open, and after cutover they stay in the old edition. Kill them before `adop phase=cleanup cleanup_mode=full`. In an earlier patching cycle such sessions, together with a full cleanup, blocked every EBS login (`enq: AE - lock`).

### 6. Import the applications

Run `patchEccFiles.pl` on the run file system. It took 6 minutes for 46 applications in English. Check `patchEccFiles.out`: every application should show `Success`. One, `osm_ecc.zip`, was skipped because it is on the script's own exception list.

### 7. Run the full loads

We ran 72 load programs one after another from a script that calls `fnd_request.submit_request` and waits for each request **and its child requests** before starting the next. This keeps the memory use of the ECC server predictable, and you know which load caused a problem.

- The parent request can complete normally while a child has failed. Check the children, or the job status in ECC.
- An empty data set is not always an error. Of 281 data sets, 137 stayed empty, most of them for modules without data in our environment. Compare with what you use, and look into the ones that should have data.

### 8. Give users access

V16 adds new roles. Compare all ECC roles with the ones already linked to responsibilities, and link the missing ones with `UMX_ECC_RBACAuto.sh` and a CSV file that contains only the new lines. Then clear the cache in Functional Administrator.

- Four new V16 roles were not yet in the version of KA980 we used. We derived their responsibilities from the seeded menus and grants.
- Some dashboards are granted through the ECC roles and not through menus, so searching the menus for a dashboard function does not find them.

## Problems we hit

### WebLogic stack patch bundle fails its precheck

The precheck (`CheckApplicable`) reported that `jersey-cdi1x` JAR files under `oracle_common/modules` did not exist. ECC moves five WebLogic JAR files to `Middleware/backup` on purpose. Move them back to their original places, apply the bundle, and move them out again before starting ECC. Expect the same with every later WebLogic patch.

### Managed server out of memory during the loads

After almost three hours of loads, the managed server failed with `OutOfMemoryError: Java heap space` and its process ended. The upgrade had set a 2 GB heap. With 4 GB, all loads went through. A day later the server used 2.9 GB of it, and the process about 5.5 GB in total; ZooKeeper took another 1.5 GB.

Set the larger heap before the first load. Leave memory for the operating system's page cache as well, because Solr relies on it.

### "Collection not found" for General Ledger and Payroll

The General Ledger and Payroll loads failed because their data sets, which already existed on V13, had no Solr collection after the upgrade. Run these loads with the reset parameter set to `TRUE` (KB587721, KB535729). For General Ledger, a reset keeps only the ledgers named in that run, so include all the ledgers you need.

### Inventory reservations: ORA-00904 "SEGMENT1"

The generated view `MTL_SALES_ORDERS_KFV` had no `SEGMENTn` columns, so `INV_ECC_RESERVATIONS_V` was invalid and the load failed. KB599916 describes the fix: compile the Sales Orders key flexfield.

Rebuilding that view invalidated about 50 other objects, including materialized views. Run `utlrp` afterwards, and check the view again after later patching cycles.

### Property Manager payment terms: ORA-01841

"(full) year must be between -4713 and +9999" came from a descriptive flexfield segment with a date value set that contained text. KA980 describes the profile option `FND: ECC Disable Descriptive Flexfield`, which excludes a flexfield from the load. We set it to `PN_LEASE_DETAILS`. To keep the flexfield in ECC, correct the data instead.

### Human Resources data sets are empty

The loads completed without errors and loaded nothing. The HR views read lists of people that other concurrent programs fill, and these had never run. What it took:

1. Set the profile option `HR: Extension For Endeca or ECC` to `Yes`.
2. Set the profile option `Enable Security Groups` at application level for Human Resources. We used the same value as at site level (`No`), but the site value alone was not enough: "Populate Shared Tables For Person Search" failed with "Security Group profile is not found".
3. Set the extension "ENDECA or ECC" on the security profiles whose users should see people in ECC. Global security profiles are not in the Security Profile form; use the Global Profile form.
4. Run "Populate Shared Tables For Person Search" and "Populate Global Person List", then the HR loads. Run both programs before every later HR load too.

After that, two data sets failed with `ORA-28239: no key provided`: the HR package encrypts person IDs and found no key in `FND_VAULT`. We stored a random key for the module and key name that the package reads (`ECC`, `CRYPT_KEY`). We did not find this step in the notes we used, so ask Oracle Support before you do the same in production.

### Employee Expenses: missing currency

This load failed until the profile option `AP: Currency for ECC Employee Expenses` was set.

### Purchasing requisitions: ORA-01489

Oracle's code concatenates the IDs of all users linked to an employee who appears in the action history. In our demo data one employee is linked to several hundred users, and the string becomes too long. You are unlikely to see this with real data. We left it as it is.

### A data set that V16 no longer ships

One Inventory data set, `inv-item-functions`, failed with "SQL query cannot be empty or null". It was a leftover from the earlier version, and no dashboard used it. We disabled it in ECC Developer. Check for dashboards that use such a data set before you do so.

### Movement Statistics: "400 Bad Request ... applying security for dataset"

This looks like a broken upgrade but is a setup question. The security check of this new dashboard returns nothing if none of the responsibility's operating units belongs to a legal entity with movement statistics set up, and ECC reports that as an exception. Test with a responsibility that has access to such an operating unit. A site-level `MO: Security Profile` can hide it even when `MO: Operating Unit` is right.

### Messages you can ignore

- iProcurement starts a child request for image search embeddings that fails if image search is disabled.
- A dashboard opened before its first full load says that the collection was not found.

## Timings

ECC server with 4 vCPU and 12 GB memory; EBS on a single-node VM with 16 vCPU and about 25 GB memory.

| Phase | Time |
|---|---|
| `migrateEccCollections.sh`, `upgradeSchema.sh`, `upgrade.sh` | 20 minutes |
| WebLogic stack patch bundle (apply) | 4 minutes |
| ECC upgrade, from the first script to ECC running again | 35 minutes |
| EBS patches: prepare and apply | 50 minutes |
| `actualize_all` and finalize | 55 minutes |
| Cutover, full cleanup, service start (EBS downtime) | 13 minutes |
| `fs_clone` | 30 minutes |
| Import of the applications | 6 minutes |
| Full loads, all command centers (4 million documents) | 4 hours |
| Fixing failed and empty loads, RBAC | half a day |

## After the upgrade

- ECC Developer > About shows version 16.0.
- Open at least one dashboard per product from the responsibility its users have, including one that is new since your old version. A dashboard that opens with zeros may only mean that the operating unit has no such documents.
- Compare the invalid objects with the list from before the patches.
- Schedule the incremental loads again, and check for old scheduled requests that are still on hold. We run only full loads after each upgrade, because the data in this environment hardly changes.
- Delete the staging directory and the `Middleware-<n>` and `data-<n>` copies only when users have tested. After that there is no way back to the old version.
- **Moving to a newer operating system**: our ECC server still ran on Oracle Linux 7. Eleven days after the upgrade we moved it to a new Oracle Linux 9 server: same user and group IDs, same base directory, `$ECC_BASE` copied with ECC stopped, then the DNS record changed. ECC was down for 25 minutes and nothing in the WebLogic domain had to change, because the host name stayed the same and the configuration contained no IP address of the old server. Remember the firewall between the new server and the EBS database listener.
- If you plan the [update to the Next Generation Technology Stack](../ebs-next-gen-tech-stack/README.md), do the ECC upgrade first. After that update, check that EBS still forwards requests to ECC; the other note describes the include that was commented out.
