# PowerHuntShares (Trimmed Fork) — branch `no-reflection-loader`

> **This branch** additionally removes the in-memory Win32 API reflection loader entirely and replaces
> `Get-MySMBShare`'s `NetShareEnum` P/Invoke call with the standard ADSI WinNT provider. It is kept separate
> from `main` because it changes real (previously used) code, not just dead code, and has **not been tested
> against a live PowerShell/AD environment**. See the "Замена reflection-загрузчика" section in
> [CHANGES.md](CHANGES.md) for exactly what changed. Validate this branch in a lab before merging to `main`
> or using it against production.

This is an **unofficial, independently modified fork** of [NetSPI/PowerHuntShares](https://github.com/NetSPI/PowerHuntShares), maintained for internal use. It is **not affiliated with, endorsed by, or maintained by NetSPI**.

PowerHuntShares is a PowerShell tool that inventories SMB shares in an Active Directory domain, identifies potentially excessive or high-risk share permissions, and produces HTML/CSV reports. All credit for the original design and implementation goes to Scott Sutherland and NetSPI.

## Why this fork exists

The upstream `PowerHuntShares.psm1` bundles a large amount of code copied wholesale from PowerView/PowerSploit, including Active Directory modification/attack primitives (`Add-NetUser`, `New-GPOImmediateTask`, `Set-ADObject`, `Add-ObjectAcl`, `Invoke-DowngradeAccount`, …) and a large amount of unrelated reconnaissance tooling (Kerberoasting, ACL/GPO/trust enumeration, DNS zone dumping, duplicate share/file scanners) that is **never called** by the tool's own scanning workflow (`Invoke-HuntSMBShares`) or by any code that runs automatically on `Import-Module`.

Because of this, many antivirus/EDR products flag the file on static-signature and behavioral grounds — this fork removes exactly that unused code to reduce false-positive risk and unnecessary attack surface, without changing how the tool actually scans shares.

**Removed:** 57 confirmed-unreachable functions/blocks (~6,100 lines, ~23% of the file). See [CHANGES.md](CHANGES.md) for the full list, per-function line ranges, and the verification methodology used.

**Not removed / unchanged:**
- **On `main`:** the in-memory Win32 API reflection loader (`New-InMemoryModule` / `Add-Win32Type` / `psenum` / `struct` / `func`), genuinely used by `Get-MySMBShare` to call `NetShareEnum`. **On this branch (`no-reflection-loader`)**, that loader is removed and `Get-MySMBShare` is rewritten to use the ADSI WinNT provider instead — same function signature and output shape, no P/Invoke or Reflection.Emit anywhere in the file.
- The credential-parsing engine (`Get-Pw*`, ~48 functions). By default, when the scanner finds a file on a share whose name matches a known "secret" pattern (VNC configs, WinSCP/PuTTY configs, GPP `Groups.xml`/`Drives.xml`, `.rdp` files, `web.config`, etc.), it downloads the file and attempts to decrypt/extract credentials from it, writing results to `<Domain>-Shares-Extracted-Secrets.csv`. This is upstream, default behavior — **treat scan output directories as sensitive**, they can contain real plaintext credentials recovered from your environment.

This fork makes **no functional changes** to how shares are scanned, analyzed, or reported — only removes code paths that were never reachable in the first place.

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

# Run from a non-domain-joined system using alternate credentials
runas /netonly /user:domain\user PowerShell.exe
Import-Module .\PowerHuntShares.psm1
Invoke-HuntSMBShares -Threads 100 -RunSpaceTimeout 10 -OutputDirectory C:\folder\ -DomainController 10.1.1.1 -Credential domain\user
```

All commands should be run as an unprivileged domain user. See upstream README for the full parameter reference and vocabulary (Excessive Privileges / High Risk Shares definitions) — those are unchanged in this fork.

## Before running against production

- Test `Import-Module .\PowerHuntShares.psm1` and a scoped `Invoke-HuntSMBShares` run in a lab/test environment first. This fork's edits were verified structurally (brace/here-string/comment balance, full call-graph reachability, no dangling references) but not executed against a live PowerShell host during preparation.
- Decide up front whether you want the automatic secrets-parsing behavior described above. It is unchanged from upstream and enabled by default.
- Coordinate with your AV/EDR team before running — even trimmed, this tool still uses in-memory reflective P/Invoke and downloads/decrypts files, both of which are legitimate behavioral detection triggers.
