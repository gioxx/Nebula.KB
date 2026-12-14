---
slug: exchange-online-graph-upgrade
title: "Exchange Online 3.11.1 and Microsoft Graph 2.42.0 work together again"
date: 2026-12-14T12:00:00+01:00
authors: [gioxx]
tags: [microsoft, exchange, powershell, core]
---

In July we documented an [assembly clash between Exchange Online and Microsoft Graph PowerShell](/blog/exchange-online-graph-assembly-clash): the two modules could not sign in reliably in the same PowerShell 7 session, and the safest way out was to keep **ExchangeOnlineManagement 3.6.0**, the last release without WAM sign-in by default. That is no longer necessary. **ExchangeOnlineManagement 3.11.1** and **Microsoft.Graph 2.42.0** now work together in the same session, and `Connect-Nebula` signs in to both without errors.

{/* truncate */}

![Update-Module Microsoft.Graph from 2.39.0 in PowerShell 7](./update-module-graph.png)

## Tested environment

| Component | Version |
| --- | --- |
| PowerShell | 7.6.10 |
| ExchangeOnlineManagement | 3.11.1 |
| Microsoft.Graph (all submodules) | 2.42.0 |
| Microsoft.Graph.Authentication | 2.42.0 |

The modules were updated on December 9, 2026, from ExchangeOnlineManagement 3.6.0 and Microsoft.Graph 2.39.0. Since then they have been used every day for Exchange Online and Microsoft Graph administration with Nebula.Core: `Connect-Nebula` connects both services, and long series of Graph operations (licenses, groups) run without the account-picker prompts that showed up on each operation before.

## What changed

The problem had two parts: the .NET authentication libraries (MSAL) and the native WAM broker library, `msalruntime.dll`. Both modules ship their own copy of each.

- **Microsoft.Graph 2.41.0** loads Microsoft.Graph.Authentication and its dependencies in an isolated assembly load context ([PR #3789](https://github.com/microsoftgraph/msgraph-sdk-powershell/pull/3789)). Exchange Online and Graph can now each use their own MSAL version in the same process, so the `WithLogging` "Method not found" error is gone. 2.41.1 fixed the isolation after the module is removed and imported again.
- **Microsoft.Graph 2.42.0** moves to MSAL 4.92.0.

These are the authentication libraries shipped by the two releases:

| Module | Microsoft.Identity.Client | Microsoft.Identity.Client.NativeInterop |
| --- | --- | --- |
| ExchangeOnlineManagement 3.11.1 | 4.90.0 | 0.20.6 |
| Microsoft.Graph.Authentication 2.42.0 | 4.92.0 | 0.20.7 |

## The limit that remains

The isolation covers the .NET assemblies only. `msalruntime.dll` is a native library, and Windows finds a native library by name: whichever module signs in first loads its copy, and the other module ends up using that same copy. Field tests published in [issue #3394](https://github.com/microsoftgraph/msgraph-sdk-powershell/issues/3394) show that this works today because the copy shipped with Graph is newer than the one shipped with Exchange Online, and it accepts being started twice.

That is a fortunate combination, not a fix: the issue is still open. If a future ExchangeOnlineManagement release ships a newer `msalruntime.dll` than Microsoft.Graph.Authentication, the clash could come back. Check both modules after every update.

## What Nebula does

Nothing changes in Nebula.Core. `Connect-Nebula` still connects Microsoft Graph first and then Exchange Online **without WAM** (`-DisableWAM`) when a Graph session is active in the same process. That is the combination verified above, and it keeps Exchange Online away from the WAM broker that Graph already uses.

Exchange Online sign-in **with** WAM next to Graph has not been verified yet with these versions. Until it is, the `-DisableWAM` mitigation stays in place. To test it, follow [How to verify when WAM can return](/blog/exchange-online-graph-assembly-clash#how-to-verify-when-wam-can-return).

## How to upgrade

Close **every** PowerShell window first: loaded module DLLs stay loaded until the process ends. Then, in a new window:

```powershell
Update-Module ExchangeOnlineManagement
Update-Module Microsoft.Graph

# Remove older versions of every Microsoft.Graph submodule: mixed Graph versions are another source of conflicts
Get-InstalledModule Microsoft.Graph* | ForEach-Object {
    Get-InstalledModule $_.Name -AllVersions | Where-Object Version -ne $_.Version | Uninstall-Module -Force
}
```

Add `-Scope AllUsers` (from an elevated window) or `-Scope CurrentUser` to `Update-Module` to match where the modules were installed.

`Update-Module` installs the new release next to the old one. The previous ExchangeOnlineManagement version is still on disk, which is useful for going back:

```powershell
Get-InstalledModule ExchangeOnlineManagement -AllVersions | Select-Object Name, Version
```

Open a new PowerShell window, connect and check the versions that are actually loaded:

```powershell
Import-Module Nebula.Core
Connect-Nebula

Get-Module ExchangeOnlineManagement, Microsoft.Graph.Authentication | Select-Object Name, Version
```

You should see ExchangeOnlineManagement 3.11.1 and Microsoft.Graph.Authentication 2.42.0. Remember that ExchangeOnlineManagement 3.10.0 and later require PowerShell 7.6 or later.

## Going back

If something fails, open a new PowerShell window and load the previous Exchange Online release before connecting:

```powershell
Import-Module ExchangeOnlineManagement -RequiredVersion 3.6.0
Import-Module Nebula.Core
Connect-Nebula
```

When the new versions have worked for a while, remove the old one (all PowerShell windows closed):

```powershell
Uninstall-Module ExchangeOnlineManagement -RequiredVersion 3.6.0 -Force
```

## How to follow the investigation

- [microsoftgraph/msgraph-sdk-powershell issue #3394](https://github.com/microsoftgraph/msgraph-sdk-powershell/issues/3394): still open, with the field tests on native library loading.
- [Microsoft Graph PowerShell releases](https://github.com/microsoftgraph/msgraph-sdk-powershell/releases) and the [ExchangeOnlineManagement version history](https://www.powershellgallery.com/packages/ExchangeOnlineManagement): check them before every update.
- The [original article](/blog/exchange-online-graph-assembly-clash) keeps the full analysis, the cleanup steps for mixed module versions and the WAM verification procedure.
