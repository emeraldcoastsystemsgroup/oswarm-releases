# Open Swarm Releases

Release installers and SHA-256 checksum files for **Open Swarm** and **Open Swarm Orbit**.

- **Website & setup guides:** https://oswarm.ai/run-local/
- **Orbit browser companion:** https://oswarm.ai/orbit/
- **Support:** https://oswarm.ai/support/
- **Privacy policy:** https://privacy.oswarm.ai/

Verify downloaded installers against each release's `SHA256SUMS.txt` before running.

## Which component do I need?

| Component | Purpose | Setup guide |
| --- | --- | --- |
| Swarm server | Hosts your workspace, accounts, applications and stored data. Install once on a server you manage. | [Getting started](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/getting-started.md) |
| Orbit | Connects a supported computer to your existing workspace. Install on each computer you want to connect. | [Orbit setup](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/orbit.md) |
| Applications | Add workflows inside your Swarm workspace. Install through App Loader. | [Public catalog](https://github.com/emeraldcoastsystemsgroup/oshal-apps) |

The server's pinned container image is distributed through GitHub Container
Registry; its installers and deployment templates live in
[oswarm](https://github.com/emeraldcoastsystemsgroup/oswarm). The kernel's source
is maintained separately. This repository holds release assets, not a kernel
source checkout.

**Licensing.** Server and Orbit releases offered under the
[binary licence](BINARY-LICENSE.md) are free to download and run for personal, non-commercial use on machines you control; business use needs a commercial licence.
The binary licence also restricts redistribution, resale, sublicensing, hosting for others,
modification and reverse engineering. Previously published releases retain their original
licences; check the licence supplied with your exact release. Orbit's Blender add-on keeps
the licence named in its own manifest. The files in this repository use [Apache 2.0](LICENSE).
Commercial terms: oss@oswarm.ai.

## Choose and verify a download

Open [Releases](https://github.com/emeraldcoastsystemsgroup/oswarm-releases/releases),
select the component and version you need, and read that release's notes. Server
and Orbit releases have separate versions. Choose the asset matching your
operating system and CPU architecture; do not rely on a release marked Latest to
select a different component for you.

Download both the asset and that release's `SHA256SUMS.txt`. Calculate its hash
and compare the full value with the line for the exact filename:

```powershell
# Windows PowerShell, in the download folder
Get-FileHash -Algorithm SHA256 ".\<downloaded-file>"
```

```sh
# Linux
sha256sum "./<downloaded-file>"

# macOS
shasum -a 256 "./<downloaded-file>"
```

Replace `<downloaded-file>` with the actual filename, quoting filenames that
contain spaces. A SHA-256 match checks the file against the release's checksum;
the checksum file alone is not a digital signature. If the hashes differ, stop
and download again from that release.

## After installation

Sign in to your Swarm, connect your AI provider and select applications. Orbit
Computer setup signs a computer into that existing workspace and asks for its
control/browser permissions. Use an address reachable from that computer;
`127.0.0.1` refers to that computer itself.

See [all guides](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/README.md),
[troubleshooting](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/troubleshooting.md)
and [support](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/support.md).
Include the exact release tag, asset filename, operating system and error in a report.
