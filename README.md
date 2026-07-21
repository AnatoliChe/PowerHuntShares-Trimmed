# PowerHuntShares (Trimmed Fork) — branch `secrets-opt-in`

> **This branch** (built on top of `no-reflection-loader`) additionally makes automatic secrets
> download/decryption **opt-in** via a new `-ExtractSecrets` switch (off by default). Without it, the scan
> still inventories shares, ACLs, and flags interesting files by name - it just no longer downloads and
> decrypts file contents unless you explicitly ask for that. See CHANGES.md for details. Validated with a
> real PowerShell 7 parser/import (portable pwsh, no admin rights) - see "Verification" in CHANGES.md for
> exactly what was and wasn't tested.
>
> Also includes everything from `no-reflection-loader`: the in-memory Win32 API reflection loader is removed
> entirely, and `Get-MySMBShare` uses the standard ADSI WinNT provider instead of a `NetShareEnum` P/Invoke call.

This is an **unofficial, independently modified fork** of [NetSPI/PowerHuntShares](https://github.com/NetSPI/PowerHuntShares), maintained for internal use. It is **not affiliated with, endorsed by, or maintained by NetSPI**.

PowerHuntShares is a PowerShell tool that inventories SMB shares in an Active Directory domain, identifies potentially excessive or high-risk share permissions, and produces HTML/CSV reports. All credit for the original design and implementation goes to Scott Sutherland and NetSPI.

## Why this fork exists

The upstream `PowerHuntShares.psm1` bundles a large amount of code copied wholesale from PowerView/PowerSploit, including Active Directory modification/attack primitives (`Add-NetUser`, `New-GPOImmediateTask`, `Set-ADObject`, `Add-ObjectAcl`, `Invoke-DowngradeAccount`, …) and a large amount of unrelated reconnaissance tooling (Kerberoasting, ACL/GPO/trust enumeration, DNS zone dumping, duplicate share/file scanners) that is **never called** by the tool's own scanning workflow (`Invoke-HuntSMBShares`) or by any code that runs automatically on `Import-Module`.

Because of this, many antivirus/EDR products flag the file on static-signature and behavioral grounds — this fork removes exactly that unused code to reduce false-positive risk and unnecessary attack surface, without changing how the tool actually scans shares.

**Removed:** 57 confirmed-unreachable functions/blocks (~6,100 lines, ~23% of the file). See [CHANGES.md](CHANGES.md) for the full list, per-function line ranges, and the verification methodology used.

**Additional changes on this branch (`secrets-opt-in`, on top of `no-reflection-loader`):**
- The in-memory Win32 API reflection loader (`New-InMemoryModule` / `Add-Win32Type` / `psenum` / `struct` / `func`) is removed entirely. `Get-MySMBShare` uses the standard ADSI WinNT provider instead of a `NetShareEnum` P/Invoke call — same function signature and output shape, no P/Invoke or Reflection.Emit anywhere in the file.
- The credential-parsing engine (`Get-Pw*`, ~48 functions) is now **opt-in** via `-ExtractSecrets` (off by default). Without it, files matching known "secret" patterns (VNC configs, WinSCP/PuTTY configs, GPP `Groups.xml`/`Drives.xml`, `.rdp` files, `web.config`, etc.) are still flagged by name in the report, but are **not downloaded or decrypted**. Pass `-ExtractSecrets` to restore the original upstream behavior, which downloads and attempts to decrypt/extract credentials from them, writing results to `<Domain>-Shares-Extracted-Secrets.csv`. If you use it, **treat scan output directories as sensitive** — that file can contain real plaintext credentials recovered from your environment.

Beyond these two changes, this fork makes **no functional changes** to how shares are scanned, analyzed, or reported — the rest is only removal of code paths that were never reachable in the first place.

## License

Distributed under the original 3-clause BSD license — see [LICENSE.md](LICENSE.md). Copyright (c) 2025, NetSPI. Modifications documented in [CHANGES.md](CHANGES.md).

This fork's name and any changes here are **not** used to claim NetSPI's endorsement — per license clause 3, "PowerHuntShares" and its contributors' names are not used here to promote this fork. Please report upstream bugs/feature requests to the [original project](https://github.com/NetSPI/PowerHuntShares), not here.

## Setup

```ps1
# Bypass execution policy restrictions
Set-ExecutionPolicy -Scope Process Bypass

# Import module from the current directory
Import-Module .\PowerHuntShares.psm1
```

## Usage

```ps1
# Run from a domain computer. Performs Active Directory computer discovery by default.
Invoke-HuntSMBShares -Threads 100 -OutputDirectory C:\temp\test

# Run with alternative domain credentials
Invoke-HuntSMBShares -Threads 100 -OutputDirectory C:\temp\test -Credential domain\user

# Run against a custom list of target hosts (one per line)
Invoke-HuntSMBShares -Threads 100 -OutputDirectory C:\temp\test -HostFile C:\temp\hosts.txt

# Run with automatic secrets download/decryption enabled (off by default on this branch)
Invoke-HuntSMBShares -Threads 100 -OutputDirectory C:\temp\test -ExtractSecrets

# Run from a non-domain-joined system using alternate credentials
runas /netonly /user:domain\user PowerShell.exe
Import-Module .\PowerHuntShares.psm1
Invoke-HuntSMBShares -Threads 100 -RunSpaceTimeout 10 -OutputDirectory C:\folder\ -DomainController 10.1.1.1 -Credential domain\user
```

All commands should be run as an unprivileged domain user. See upstream README for the full parameter reference and vocabulary (Excessive Privileges / High Risk Shares definitions) — those are unchanged in this fork.

## Before running against production

- This branch parses and imports cleanly under real PowerShell 7 (`Import-Module` succeeds, `Get-MySMBShare` and the new `-ExtractSecrets` switch are both wired up correctly - verified during preparation using a portable, non-admin `pwsh` install). It has **not** been run against a real Windows/Active Directory environment - `Get-MySMBShare`'s ADSI calls specifically need testing on Windows, since ADSI/`System.DirectoryServices` isn't available on Linux/macOS PowerShell at all. Test `Import-Module .\PowerHuntShares.psm1` and a scoped `Invoke-HuntSMBShares` run in a lab/test environment before production use.
- Decide up front whether you want secrets download/decryption. It's off by default on this branch — pass `-ExtractSecrets` explicitly if you want the original upstream behavior back.
- Coordinate with your AV/EDR team before running — this branch removes the two biggest behavioral triggers (the reflective P/Invoke loader and default-on credential harvesting), but it's still a script that enumerates hosts/shares across your network, which some behavioral engines flag regardless of what the code itself contains.
