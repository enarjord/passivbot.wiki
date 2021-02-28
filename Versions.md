# Versioning is here!  

PassivBot Futures has begun versioning at commit #602. This page describes how versions work and which version you should use.

**Versioning Syntax**

PassivBot will use a simplified version of Semantic Versioning 2.0.0 (https://semver.org/).

Versions have three ID numbers [MAJOR].[MINOR].[PATCH] that increment depending on the type of update:

1. MAJOR version when you make non-backwards compatible changes to the code (Ex. Configuration syntax, usage syntax etc.).  

2. MINOR version when you add functionality in a backwards compatible manner (Ex. Changing backtesting algorithm without requiring new configuration syntax).  

3. PATCH version when you make backwards compatible bug fixes, documentation updates, or minor edits (Ex. Updating the README).

**What Version Should I Use?**

The latest versions may have unknown bugs, however we still recommend updating to the latest major releases regularly. If you want to use an older configuration file, just make sure it is within the same major version. For example, PassivBot v1.0.0 configurations will be compatible with v1.1.0 configurations, but *incompatible* with v2.0.0. Additionally, the command used to run the bot may change between major versions, so check the readme for more information.

As the bot can change drastically between major updates, best form is to run new backtesting for every major version to prevent old configuration conflicts. While it may be possible to amputate old configuration data into a new version, it is not recommend.

**If I use an older version, will I be unsupported?**  

The community exists to help troubleshoot, share results, and develop. If you use an older major version, new configurations and features may not be released for your version specifically, although it may continue to be used within the community. In the future, PassivBot *may* include an option to update via command line, although at this time no such feature exists.

**Versions**  

v0.0.0 - Refers to versions prior to v1.0.0 (Not Versioned)  
v1.0.0 - Commit #602 Snapshot (Initial Version)  
v1.3.4 - Commit #649 Snapshot  
v2.0.0 - Commit #693 Snapshot  
