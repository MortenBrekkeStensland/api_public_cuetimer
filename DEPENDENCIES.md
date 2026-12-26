# Dependencies

What this repository is built from and how that is kept under review. This is an inventory, not
a software bill of materials for a release.

Last reviewed: 2026-12-26, `main` at `4219226`.

## Summary

This repository holds the CueTimer API documentation (`tcp.md` and `osc.md`) and a small Windows test client,
`CueTimerAPIClient`, as source. It contains **no third-party code**: no package references, no bundled
libraries or other binaries, and no source copied from other projects.

## Platform

The test client builds on what Windows and Visual Studio provide. Nothing is downloaded while
building.

| What | Version | Where it is set |
|---|---|---|
| .NET Framework | 4.8 | `CueTimerAPIClient/CueTimerAPIClient.csproj`, `CueTimerAPIClient/App.config` |
| Framework assemblies | `Microsoft.CSharp`, `System`, `System.Core`, `System.Data`, `System.Data.DataSetExtensions`, `System.Deployment`, `System.Drawing`, `System.Net.Http`, `System.Windows.Forms`, `System.Xml`, `System.Xml.Linq` | `CueTimerAPIClient/CueTimerAPIClient.csproj` |

The .NET Framework 4.8 is a Windows component and receives its security updates through Windows
Update.

## Bundled files

Binaries that are checked in by hand. There are none today. A binary added later (for example a
`.dll` or an `.exe`) needs a row here with its SHA-256 in the same pull request.

<!-- dependency-monitor:bundled-files -->

| Path | Component | Version | Source | SHA-256 |
|---|---|---|---|---|

## External services and downloads

None. The test client only opens a TCP connection to the CueTimer instance the user points it at.

## How this is watched

- Dependabot alerts are enabled on the repository.
- A weekly automated audit checks that the repository still has no package file and no unlisted
  binary, and reports any change.

## When to update this file

- A NuGet package or any other package file is added. The weekly audit reports the new file
  until it is covered.
- A binary is added: give it a row in the table above.
- The .NET Framework version changes.
