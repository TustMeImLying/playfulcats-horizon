# Exact stock Windows build proof

Package: playfulcats-1.0.0-survival.2.hmod
Package SHA-256: 90b7695b00fab2ecc1f71f60f0b90dae94d1f699ec7b7c15294d036d386bf9c8
Game: Horizon 26.3, 8f83e5c85ae3b9a117f742e8d91170c5c9080a06
Platform: x86_64-pc-windows-gnu, stock signed launcher/SDK
Standalone runtime manifest SHA-256: c391f138c6002b362da00f33bd51cc337af473e5f2811a0a89f91c528c51f726

The isolated launcher native build exited 0, installed its runtime, and selected only the playfulcats mod (no omitted mods). The runtime libraries were checked against the hashes in the build receipt. No production changes were made. This is compilation proof, not a claim of feature parity.

The exact release runtime also passed an isolated Windows dedicated-server smoke test against a disabled-mod control: the enabled cat moved the original single wool item without duplicating it, the disabled control did not, and the enabled test saved the world. This confirms the wool interaction, not all original animations or Linux gameplay.
