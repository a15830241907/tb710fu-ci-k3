# TB710FU Self-Build Provenance: K3 (dev + PR #86 + PR #87, 4K — V2/V3 kernel)

This repository is a **source-only CI build mirror** for a self-built Lenovo Xiaoxin Pad Pro GT (TB710FU, SM8650Q-AB, 12 GiB physical RAM) kernel.

## Exact source formula
- `origin/dev` `a5a040f2e88b02248a1cbfa9b6ed96a29e631d82`
- + PR #86 `2a38ead0c33db979753250ca0b32a4f52e3ea863`
- + PR #87 `41c7b76cfe61994d67975bd58e51b8737be3103f`
- 4 KiB pages + native CS hash cache enabled
- Zero custom C/C++ changes — exact upstream merge

Official upstream baseline: `limingerf/UniXNU-tb710fu` `dev` commit `a5a040f2e88b02248a1cbfa9b6ed96a29e631d82`.
- PR #86 head `2a38ead0c33db979753250ca0b32a4f52e3ea863` (`fix(Tb710fuInput): restore wall clock across platform sleep`, adds `0052-tb710fu-rtc-utc-provider.patch`).
- PR #87 head `41c7b76cfe61994d67975bd58e51b8737be3103f` (DPU INTF scanout stop/restart across sleep, CPU/DDR/L3 vote reduction across sleep, brightness/DPMS retries).

## Page size & code-signature policy (4 KiB, deliberately)
- `configs/tb710fu_macos_defconfig`:
  - Removed `-DXNU_ARM64_16K_PAGES=1` from `CONFIG_XNU_EXTRA_CFLAGS` -> `PGSHIFT=12` (4 KiB CPU pages).
  - Set `CONFIG_XNU_NATIVE_CS_HASH_CACHE=y` (required with 4 KiB pages so `cs_validate_codedirectory` does not fail with `EBADEXEC`; enforced by `tools/tb710fu_boot_layout.py`).
- Why 4 KiB: `docs/TB710FU_BOOT_LAYOUT.md` states `PGSHIFT=12` satisfies both `SIZE_2MB` and `SIZE_32MB` DarwinBoot UEFI builds, whereas `PGSHIFT=14` requires `SIZE_32MB` UEFI only.
- `board.toml` `payload.kernel_args` is **intentionally unchanged** so upstream `test_default_board_is_unchanged` and boot-arg registry tests pass unmodified. Runtime display/memory tuning is supplied only in the local FAT `unixnu.toml` (never committed to Git).

## Untouched hardware identity & packaging inputs
- CPU core table, ADT, serial number, persistent Data seed/password hash, AVB signing keys: all handled **offline on the local Windows build machine**, never committed to Git.
- Official ADT master used locally: RC1 `vendor.template` 17,152-byte ADT (which matches this device's real FDT CPU MPIDRs `0x0, 0x300, 0x400, 0x500, 0x600, 0x700` and keeps `cpu@100`/`cpu@200` `fail`, keeps `arm-io/intc` interrupt controller, `psci`, `sleep-disabled`, `PackedRAMDisk`, no `ephemeral-storage`).

Role: powers **V2 Stable** (M1 9.59 GiB memory, D60 anti-flicker args) and **V3 Latest Fix** (M2 10.76 GiB memory, D60 args; V3-M1 fallback also provided).
## How to verify CI output
Each `macos-kernel.yml` run with `stage=prelink` runs `tools/ci_kernel.py native` (enforcing `check_build` on `assym.s` and `ubc_subr.o.json`) then `tools/ci_kernel.py prelink` in the same job (`archive_verification: same-run-native`).
Expected `build-result.json` fields:
- `stage == "prelinked"`, `prelink_skipped == false`
- `xnu_page_policy == {"arm_pgshift": 12, "kernel_page_bytes": 4096, "native_cs_hash_cache": true}`
- `usb_cdc_transport_linked == true` and `source_storage_linked == true`
