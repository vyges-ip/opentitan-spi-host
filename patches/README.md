# Patches — opentitan-spi-host

This mirror carries upstream's files exactly as upstream ships them. Every change we need is a
patch here, applied after download in file-name order with `git apply -p1` from the repository
root (heddle and soc-generator both do this, and refuse the build if a patch does not apply).
The upstream-sync workflow checks that every patch still applies before it commits a sync, so an
upstream change under a patch stops the sync instead of being masked.

| Patch | File | What and why |
|---|---|---|
| `0001-racl-policy-tieoff-constant.patch` | `rtl/spi_host_reg_top.sv` | Replaces `assign unused_policy_sel = ^racl_policies_i;` with a constant. The XOR-reduce over the RACL policy struct vector is rejected by Vivado 2025.2 (`[Synth 8-2158] illegal operand for operator ^`); the signal drives nothing, so the constant is equivalent with RACL disabled. Remove the patch when upstream drops or rewrites that line. |

`spi_device_pkg` (the passthrough types in `spi_host`'s ports) comes from the
`opentitan-spi-device` mirror, a declared dependency; the stub package that used to stand in for
it was removed with `vyges-overlays/`.
