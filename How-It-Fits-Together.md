> _Generated from the [thetowersdk repository](https://github.com/TmRxJD/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# How It Fits Together


```
playerInfo.dat ──decodePlayerInfoSaveBytes()──► save root (plain object)
                                                     │
                     ┌───────────────────────────────┼──────────────────────────────┐
                     ▼                               ▼                              ▼
           readLabsFromSaveRoot()   readModulesFromSaveRoot()     readVaultFromSaveRoot()
                     │                               │                              │
                     ▼                               ▼                              ▼
               typed lab data                 typed module data             typed vault data
```

The **save root** is a plain JavaScript object. Extractors read from it and never modify it, so you
can run as many as you like over the same root.

---
