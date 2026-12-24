# s665l-kernel-ci

CI proof-build for the itel S665L (Unisoc Tiger T606 / UMS9230, qogirl6):

- Kernel source: Bocchi-The-Dev/kernel_unisoc-5.4 @ 4d2f5752c18cc9cb307f5cb314128ca9feaa970f
- Root: SukiSU Nova `builtin-new` @ 5a3ec4145059ed2c4f22c70a16a28a616e104c33 (sparse, kernel/ only)
- SUSFS: enabled via CONFIG_KSU_SUSFS=y in configs/build1-sukisu-nova-susfs.config
- Localversion pinned to stock (`-android12-9-660874-g69e12e217bbb-ab542`), CONFIG_MODULE_SIG off so stock vendor modules still load

Builds `Image` only (like upstream CI) and uploads Image.xz + final.config as artifacts.

Learning project. Nothing here flashes a partition by itself.
