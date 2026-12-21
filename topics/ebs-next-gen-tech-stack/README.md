# EBS 12.2: updating to the Next Generation Technology Stack

| | |
|---|---|
| Tested with | EBS 12.2.15, R12.AD.C.Delta.18 / R12.TXK.C.Delta.18, R12.ATG_PF.C.Delta.14, Oracle Database 19.33, Oracle Linux 8.10 application tier, November 2026 CSPU, single node |
| Last reviewed | 2026-12-21 |
| Oracle references | KA1014 *FAQ: Oracle E-Business Suite Next Generation Technology Stack*; KA1357 *Preparing Oracle E-Business Suite Release 12.2 for the Update to the Next Generation Technology Stack*; KA1371 *Updating Oracle E-Business Suite Release 12.2 to the Next Generation Technology Stack Using Online Patching*; KA1608 *Consolidated List of Oracle Fusion Middleware Patches and Bug Fixes for EBS 12.2 - Next Gen Tech Stack*; KA1823 *Next Generation Technology Stack Guidelines for Customizations*; KA1181 *Using Oracle Analytics Publisher with Oracle E-Business Suite Release 12.2* |

## Summary

The Next Generation Technology Stack replaces the application tier middleware of EBS 12.2 (Fusion Middleware 11g, WebLogic 10.3.6, Forms and Reports 10.1.2, JDK 7) with Fusion Middleware, WebLogic, Forms and Reports 14.1.2 and JDK 17. It is not an EBS upgrade: the update runs in one dedicated online patching cycle, driven by the Technology Stack Update Assistant (`tsua`), and applies a migration patch that Oracle builds for each environment's exact code levels.

We updated two single-node 12.2.15 environments in December 2026: a pilot clone first, then the environment it was cloned from. This note records the order of work, what took how long, and the problems that are not obvious from Oracle's documents. Read KA1357 and KA1371 for the authoritative steps; they change often.

## Before you start

- **Plan in phases.** The prerequisites (database release update, AD/TXK and ATG_PF delta packs, latest CPU, Analytics Publisher, system schema migration) are ordinary patching cycles that can run weeks before the update. Only the update itself needs a dedicated window.
- **Pilot on a clone.** A clone of the target with the same code levels shows the real timings, memory use and the problems with your customizations, without risk.
- **Every environment needs its own migration patch.** Even with identical code levels, Oracle builds the patch from each environment's own manifest. Allow one to two working days between the manifest upload and the patch.
- **No patches between manifest and update.** Any patch applied after the manifest is generated means a new manifest and a new migration patch.
- **There is no way back except a restore.** After the cleanup phase the old 10.1.2 Oracle home is deleted. Take a VM snapshot or a full backup before the update and keep it until users have tested.
- **Not everything is supported yet.** Check KA1371 for features not yet available on Next Gen (for example standby/disaster recovery and some localizations and runtime translations) and compare them with what you use, including installed languages.

## Steps

### 1. Readiness check

Download the readiness checker named in KA1357, run adadmin "Maintain Snapshot" for the complete APPL_TOP, then `tsua readiness`. Neither changes anything except the snapshot.

- Do not pipe passwords into adadmin for the snapshot (`menu_option=UPDATE_CURRENT_VIEW`): it did not read the EBS_SYSTEM password from the pipe, looped on the prompt and wrote gigabytes of log within a minute. Run it interactively, for example in `tmux`. It took 20–30 minutes for about 2.3 million rows.
- The manifest utility `adgentsu.pl` (step 3) runs the same Maintain Snapshot unattended: it reads the APPS user name (an empty line for the default), the APPS and the EBS_SYSTEM password from standard input and calls adadmin with a defaults file, which does not loop.
- `tsua readiness` reads the APPS and WebLogic passwords from standard input and retries forever on empty input; wrap it in `timeout` when you script it. It took about 10 minutes.
- Read `adcustlist.rpt` in the readiness log directory: it lists the custom forms, libraries, Java and C code that need attention. Delete leftovers it finds, such as old copies of `customall.jar` or `CUSTOM.pll` backups.
- The checker does **not** test the Analytics Publisher migration or the Secure Configuration Console, and some known issues in KA1371 (short time zone IDs such as `EST` in the context file or JVM options, application and database tier time zones that differ, `TrustedProxyIPs` in `oracle_apache.conf`). Check those yourself.

### 2. Prerequisites in normal patching cycles

The current list is in KA1357 and KA1371. What we learned along the way:

- **Database release update**: run the EBS Technology Codelevel Checker (ETCC) afterwards; the AD/TXK delta packs need its database fixes.
- **Analytics Publisher instead of the embedded BI Publisher 10g** (KA1181): applying the patches does not change the engine; setting `s_xdo_runtime_release=xdo12c` and running AutoConfig does. Do the switch on its own, with its own tests, before the update, while the old engine is still a fallback.
  - Before stopping the application tier, check that no long concurrent request is running: the old internal manager waited for one, and the new one could not get its lock.
  - "XML Publisher Template Re-Generator" logged about a thousand SEVERE lines for RTF templates. They are not fatal; Analytics Publisher validates templates more strictly.
  - Custom code that uses BI Publisher 10g classes directly (in our case `DataTemplateGenerator`, which only exists in `xdo10g.zip`) fails after the switch, while the request may still complete Normal. Test every custom program that touches XML Publisher.
- **Secure Configuration Console**: all checks must be remediated or suppressed before the manifest. On a long-running environment expect several failures:
  - Any grant to PUBLIC on an object in a schema registered in EBS fails `FND_APPS_IND_PUBLIC`, including grants that third-party tools create.
  - Default passwords on seeded, locked accounts fail `FND_DB_DEF_PSWD`. Accounts registered in EBS must be changed with `AFPASSWD`, the others can get a random password and stay locked.
  - Diagnostics profiles are only accepted at user level.
  - Enabling Allowed Resources (`FND_JSP_UNREST_ACC`) needs an oacore restart; test custom pages and links afterwards. `FND_WEB_RESOURCE_AUDIT` shows which resources would have been rejected.
  - Checks can be suppressed only in the console, not on the command line.
- **`fs_clone`** before the update cycle starts.

### 3. Manifest and migration patch

- Generate the manifest with `adgentsu.pl` (15–30 minutes; it runs Maintain Snapshot again and can run unattended, see step 1). Its output says that a manifest cannot be generated on systems with FMW 14.1.2 before it reports the current stack: this is informational.
- Open a service request in the Next Generation Technology Stack category for a migration patch request, and attach `adgentsu.txt`.
- Expect an automated first answer with generic advice and no patch. Reply that the prerequisites are met (list your code levels and that the readiness checker passed) and ask for the migration patch and an analyst. The patch came within a day; its download password was valid for seven days and only for that environment.

### 4. Stage area

- Download the Fusion Middleware 14.1.2 media (Infrastructure, Forms and Reports, Web Tier) from Oracle Software Delivery Cloud and the patches named in KA1371. Keep the original file names: `buildStage.sh` looks for them.
- Build the stage area on **local disk**, not on a network share. It took about 15 minutes and 11 GB.
- The `unzip` of Oracle Linux 8 failed on archives over 2 GB ("cannot find"). Use the `unzip` bundled in the install pack, which handled them.

### 5. The update

1. `adop phase=prepare`, then `tsua precheck`.
   - The precheck fails if the patch domain's `config` directory holds more than 500 `backup_config*.xml` files. Move all but the newest ones out, on both file systems, rather than skipping the validation.
2. **Stop the run file system's application tier except Node Manager and the AdminServer.** OPatch applying the WebLogic bundle uses a Java heap of up to 5 GB. On a VM with the application tier running, available memory dropped to almost nothing and Node Manager restarted servers that the kernel had killed. This makes the `tsua update` time user downtime; plan the window accordingly.
3. `tsua update` with the migration patch and the consolidated corequisite patch. It reads all passwords from standard input, so it can run detached (`setsid nohup`). The new FMW schema password needs at least two upper-case letters. `tsua` is restartable; `tsua status` shows progress. It took 1 hour 40 minutes and 2 hours on our two runs.

### 6. Patch file system, before cutover

- Upgrade OPatch in both new Oracle homes (FMW and OHS), then apply the Fusion Middleware patches of KA1608, relink, regenerate the JARs, and run AutoConfig on the patch file system with the newer `PERL5LIB` KA1608 names. Run ETCC `checkMTpatch.sh` against the patch file system afterwards. This took about 50 minutes.
- adadmin JAR regeneration with the passwords on standard input failed with ORA-01017 for EBS_SYSTEM, although the password was correct. Run it interactively, or with a defaults file in which forced JAR generation is set.
- **JAR signing**: `tsua` regenerates the JARs, so sign them again with your code signing certificate before cutover.
- **Trust store**: `tsua` installs a new JDK 17 with its own `cacerts`. Certificates you imported into the Classic JDK (an internal CA, or partners for Payments or XML Gateway) are not there. Import them again, otherwise outbound TLS fails with `PKIX path building failed`.
- **JVM heap sizes**: the effective heap of each managed server comes from the WebLogic domain, not from the context file. The 14c servers need more: oafm ran out of memory deploying its libraries at 512 MB and 1 GB and started with 2 GB. Set the heaps in the patch domain (WLST or console) before cutover.
- **OHS on ports 80/443**: the new OHS binary `launchs` must be owned by root with mode 4750, otherwise cutover validation stops. Repeat this on the other file system after `fs_clone`.
- **Custom code** (KA1823): recompile custom forms and libraries with the Forms 14c `frmcmp_batch` (there is no `frmcmp_batch.sh` any more) and replace them on the patch file system. Compile with 10.1.2 first and keep the warnings: only new ones matter. FRM-32093 was the only new one and can be ignored. Check custom Java with `jdeps -jdkinternals`; class files compiled for Java 7 ran unchanged on JDK 17.

### 7. Finalize, cutover and service start

- `adop phase=finalize`, then `adop phase=cutover mtrestart=no`, and **start the services one at a time** (Node Manager, AdminServer, OHS Node Manager, OHS, oacore, forms, oafm, the remaining servers, then the concurrent managers), watching available memory after each.
- Starting everything at once after our first cutover drove the load above 200 for 45 minutes and ended with oacore killed for lack of memory. Each managed server start also runs a provisioning helper JVM of 550–800 MB. `vm.swappiness=0` made it worse; with 10 a start of all services at once survived, but only just.
- External connections (integrations, other applications) can keep sessions in the old edition after cutover. Kill them before `adop phase=cleanup`.
- Then `adop phase=cleanup cleanup_mode=full` and `adop phase=fs_clone`. The cleanup deletes the backup of the 10.1.2 Oracle home that `tsua` kept: from here on, only a restore takes you back.

## Problems we hit

### Scripts with hard-coded Classic paths

Anything that names a path of the Classic stack breaks: the 32-bit JDK (`jdk32`), the 10.1.2 Oracle home, `$FMW_HOME/webtier/instances`, `patch_wls1036`, the location of `mod_wl_ohs.conf`. On Next Gen:

- OPatch is `$FMW_HOME/OPatch/opatch`.
- The WebLogic domain is under `<file system>/EBS_FMW_config/<host>/WLS/domains/EBS_domain`.
- OHS configuration is under `<file system>/EBS_FMW_config/<host>/OHS/OHS_domain/config/fmwconfig/components/OHS/instances/EBS_web/`.
- Concurrent programs find `sqlplus` and `sqlldr` in `$FMW_HOME/bin` (the 14c client) and `java` in `$COMMON_TOP/util/jdk64` (JDK 17).

Check your own host programs, init scripts, monitoring, log cleanup and `adop_sync.drv` entries for these paths. Prefer the run file system's environment over a fixed path to one file system: after the next cutover, a fixed path points to the patch file system.

### Include for Enterprise Command Center commented out

After an AutoConfig run, the `include ecc.conf` line in `oracle_apache.conf` was commented out, and Enterprise Command Center pages returned 404. Clearing the context variable `s_ecc_conf_comment` was not enough: AutoConfig rendered the include again only after we set it to a single space (AutoConfig then stores it back as empty). After every AutoConfig, check that the include is active.

### Memory

The 14c application tier used about twice the memory of the Classic one on the same environment: 6.6 GB instead of 3.5 GB resident for AdminServer, oacore, forms and oafm. A VM that is comfortable on Classic may not be on Next Gen; size it before the update, or decide which managed servers you do not need.

### Disk space

The update used about 37 GB on the application tier (stage area 11 GB, media 10 GB, unzipped patches, the new Oracle homes). Afterwards, `tsua` left 15 GB of unzipped middleware patches in the instance's `temp/patches` directory, which neither cleanup nor `fs_clone` removes; they can be deleted once the patches are applied.

### Invalid objects

About 60 new invalid synonyms belonged to the FMW 14c audit schemas that `tsua` creates. Compare the invalid objects with the list from before the update.

## Timings

Single-node VM, 16 vCPU, about 26 GB memory, 12 GB SGA.

| Phase | Time |
|---|---|
| Maintain Snapshot + readiness check | 40 minutes |
| Manifest (`adgentsu.pl`) | 15–30 minutes |
| Migration patch from Oracle | 1 working day |
| Stage area | 15 minutes |
| `adop prepare` + `tsua precheck` | 10 minutes |
| `tsua update` (user downtime) | 1 hour 40 minutes |
| FMW patches, relink, JARs, AutoConfig, ETCC, signing | 1 hour |
| Forms compile | 5 minutes |
| Finalize + cutover | 10 minutes |
| Service start, one at a time | 5 minutes |
| Cleanup + `fs_clone` | 30 minutes |

From the start of `tsua update` to users back on the system: about 3 hours.

## After the update

- Test: login, forms, concurrent managers, Analytics Publisher output, custom programs and integrations, and the main batch programs of each module you use (imports, posting, interfaces): many of them are relinked by the update.
- Patches for EBS now come as `R12.TECH.B` versions, and service requests are logged against the Next Gen release (for example 12.2.15.TECH.B).
- Update your runbooks, monitoring (new ports, processes and log paths) and backup scripts for the new directory layout.
- Delete the stage area, media and unzipped patches once users have tested.
