# ACE SignalForce — v0.3.6

[Open SignalForce](https://rolrichman.github.io/ace-signalforce/)

Experimental, local-first browser communication: direct one-to-one WebRTC voice and text, local settings, and offline app cache. Atlas Intelligent Execution is a deterministic local command engine; it does not require an AI API, send messages or connect peers autonomously. Spoken replies need a local English device voice; written replies always remain available. Guide language selection is not whole-page translation.

## Release notes
- Atlas commands for connection state, pairing guidance, themes, motion, utilities and embedded entertainment.
- Focus mode keeps radio, pairing and emergency controls available while hiding selected secondary sections.
- ACE blue default for fresh installations; saved themes preserved.
- Voice stops when radio transmission starts; answer/reset race and screen wake-lock lifecycle hardened.
- Offline cache revision v036.

## Device acceptance checklist (not yet verified)
1. Load the HTTPS page on Samsung Chrome and Fire tablet; verify version and offline cache status.
2. Both devices on the same non-guest Wi-Fi or hotspot: A creates invitation, B imports and accepts, A imports answer and completes pairing. Keep original tabs open.
3. Test speech both directions, release-to-mute, toggle, speaker, text, wake lock and recovery after network interruption. No transmission while hidden or unfocused.
4. Verify Atlas commands: check connection, help connect, change theme to gold, open compass, start/pause timer, motion off, focus on/off, stop voice. Verify written replies with speech unavailable and when radio is active.
5. Confirm entertainment embeds online, focus restores sections, saved settings survive reload, compass practice mode is labeled, and peer-only SOS requires a connected peer.
6. Disconnect internet while preserving local Wi-Fi, reload the cached page, pair fresh and repeat voice/text tests. Do not assume hotspot behavior on every device.

No Bluetooth, mesh relay, background calls, remote emergency dispatch, verified user accounts or multi-peer channels in this release. Family Circle and conversation labels are local organizational features, not access controls. WebRTC media/data is encrypted in transit; pairing files should only be exchanged with trusted peers.

Rollback snapshot: `backup/ace-v0.3.5-20261130`.
