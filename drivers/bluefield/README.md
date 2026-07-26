# bluefield-drivers extension

This aarch64-only system extension provides the NVIDIA BlueField SoC platform
drivers that are not included in the existing `mellanox-drivers` extension:

- `mlxbf-tmfifo` — rshim virtual console and `tmfifo_net0`
- `mlxbf-bootctl` — BlueField firmware boot control
- `mlxbf-pmc` — BlueField performance monitoring counters
- `mlxbf_gige` — BlueField OOB 1GbE
- `dw_mmc-bluefield` — BlueField-2 eMMC support
- `gpio-mlxbf2`, `gpio-mlxbf3`, and `pinctrl-mlxbf3`
- `i2c-mlxbf`

## Dependency

The extension must be built against a `pkgs` kernel image whose arm64
configuration enables these drivers as modules. The matching kernel change is
tracked in the `kernel/build/config-arm64` file in the companion `pkgs`
repository. Build and publish that kernel image first, then pass its image
reference through the normal `BUILD_ARG_PKGS_PREFIX` and `BUILD_ARG_PKGS`
arguments.

The extension is intentionally separate from `mellanox-drivers`, which covers
the ConnectX/BlueField NIC and RDMA modules.

## Installation

See [Installing Extensions](https://github.com/siderolabs/extensions#installing-extensions).
Enable the modules in the Talos machine configuration as needed:

```yaml
machine:
  kernel:
    modules:
      - name: mlxbf-tmfifo
      - name: mlxbf-bootctl
      - name: mlxbf-pmc
      - name: mlxbf_gige
      - name: dw_mmc-bluefield
      - name: gpio-mlxbf2
      - name: gpio-mlxbf3
      - name: pinctrl-mlxbf3
      - name: i2c-mlxbf
```

The modules must be built against the exact Talos kernel version running on
the node. This extension cannot be built successfully until a `pkgs` kernel
image containing the enabled modules is published.
