# s665l-kernel-ci

CI proof-build for the itel S665L (Unisoc Tiger T606 / UMS9230, qogirl6):

- Kernel source: Bocchi-The-Dev/kernel_unisoc-5.4 @ 4d2f5752c18cc9cb307f5cb314128ca9feaa970f
- Root: SukiSU Nova `builtin-new` @ 5a3ec4145059ed2c4f22c70a16a28a616e104c33 (sparse, kernel/ only)
- SUSFS: enabled via CONFIG_KSU_SUSFS=y in configs/build1-sukisu-nova-susfs.config
- Localversion pinned to stock (`-android12-9-660874-g69e12e217bbb-ab542`), CONFIG_MODULE_SIG off so stock vendor modules still load

Builds `Image` only (like upstream CI) and uploads Image.xz + final.config as artifacts.

Learning project. Nothing here flashes a partition by itself.

## MeowSU build (build-meowsu.yml)

Same S665L source/config base, root = MeowSU (crexmez/meow-su @ 8204ea4a, KernelSU-Next v3.4.2-based fork).

- Manager package: `com.crxmz.meowsu`
- Manager signature pins passed to kernel build: `KSU_NEXT_MANAGER_SIZE=0x32b`, `KSU_NEXT_MANAGER_HASH=c90a0f30cff92e7f41d10194abfca1e06d5f3ddfedab44cb68de59ab0bf1c6f2` (MeowSU release keystore cert, SHA-256 of DER)
- Manager APK must be signed with the same keystore (stored as secrets on crexmez/meow-su; private backup kept by owner — lose it and every installed kernel+manager pair must be replaced)
- Config: `configs/build-meowsu.config` (SukiSU-based config; olddefconfig drops SukiSU-only symbols, CONFIG_KSU=y kept)
