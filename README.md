# VitanCut Updates

Public distribution feed for [VitanCut](https://github.com/gmmbcrimea/VitanCut).

- **Release**: stable numeric versions, also available to legacy clients and the installer in the original repository.
- **Preview**: new functionality published independently of the stable feed.
- **Hotfix**: cumulative fixes for the installed channel and compatibility line.

Clients read `channels/index.json`. Every entry references an immutable archive with a SHA-256 checksum and embedded build identity.

The **Publish VitanCut updates** workflow synchronizes stable releases automatically. For a manual run, choose `stable`, `preview`, or `hotfix`; Preview and hotfix runs require a source reference, numeric Windows version, display version, and version-specific notes in the source repository. Hotfixes additionally require a matching published compatibility line.

Publication uses this repository's built-in GitHub Actions token. No personal token is stored in this repository. A package is indexed only after its anonymous public download has been verified.

Implementation and operating details: [update channels transition](https://github.com/gmmbcrimea/VitanCut/blob/main/docs/UPDATE_CHANNELS.md).
