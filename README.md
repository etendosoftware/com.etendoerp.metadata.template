# com.etendoerp.metadata.template

[![Release](https://img.shields.io/github/v/release/etendosoftware/com.etendoerp.metadata.template?label=release)](https://github.com/etendosoftware/com.etendoerp.metadata.template/releases)  
[![Build](https://img.shields.io/github/actions/workflow/status/etendosoftware/com.etendoerp.metadata.template/gradle.yml?label=build)](https://github.com/etendosoftware/com.etendoerp.metadata.template/actions)  
[![License](https://img.shields.io/github/license/etendosoftware/com.etendoerp.metadata.template)](https://github.com/etendosoftware/com.etendoerp.metadata.template/blob/develop/LICENSE)

---

This module is part of the **EtendoERP** ecosystem and acts as the template module for [com.etendoerp.metadata](https://github.com/etendosoftware/com.etendoerp.metadata).

This module is **required** to run the new Etendo UI:  
👉 [com.etendoerp.mainui](https://github.com/etendosoftware/com.etendoerp.mainui)

---

## What it delivers

Configuration script changes (`src-db/database/configScript.xml`) on records of other modules:

- the icons of the menu entries (`AD_MENU.EM_ETMETA_ICON`);
- the colors of the list values (`AD_REF_LIST.EM_ETMETA_COLOR`);
- dictionary flags of some processes (`OBUIAPP_PROCESS.EM_SMFMU_SCAN`, `ISCANADDRECORDSTOSELECTOR`).

It delivers **no JavaScript**. The process scripts of the new UI live in the module that owns each process
(`web/<javaPackage>/newui/`), see
[Process JavaScript Delivered by Modules](https://github.com/etendosoftware/com.etendorx.workspace-ui/blob/main/docs/process/definition/module-scripts.md).

## Exporting a change

1. Install this module from source and set it **In Development**.
2. Change the value in the database.
3. Run `./gradlew export.config.script`.

The export regenerates the whole file from the **local** database. Entries of menus or lists that belong to bundles
not installed locally come out as deletions, and `versionInfo` takes the local core version. **Commit only the
entries of the rows you changed**; never the deletions or the version change.
