LinPad 1.5.0 + touch fix, built on GitHub Actions.

Workflow: .github/workflows/build-ipa.yml

- Builds fspecii/LinPad at the ref you dispatch with (default main, which already carries the #10 popup-layer hit-testing fix).
- Embeds the 1.5.0 Linux system (wl-bridge is unchanged between v1.5.0 and main, so the guest side stays exactly what 1.5.0 shipped).
- Signs ad-hoc with the same entitlements as the official release, so AltStore/SideStore can re-sign it with your Apple ID.
