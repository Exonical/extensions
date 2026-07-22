# mellanox-drivers extension

This system extension provides Mellanox/NVIDIA networking kernel modules built against a
specific Talos version, enabling Mellanox ConnectX network cards, BlueField DPUs, and
RoCEv2/RDMA workloads.

## Modules

Ethernet / DPU drivers:

- `mlx5_core`, `mlxfw` — ConnectX-4/5/6/7 and BlueField DPU core driver (Ethernet/InfiniBand)
- `mlx4_core`, `mlx4_en` — ConnectX-3 Ethernet driver

InfiniBand / RDMA / RoCEv2:

- `ib_core`, `ib_uverbs`, `ib_umad`, `ib_cm`, `iw_cm` — InfiniBand core and user-space verbs
- `rdma_cm`, `rdma_ucm` — RDMA connection manager
- `ib_ipoib` — IP over InfiniBand
- `mlx5_ib`, `mlx4_ib` — Mellanox InfiniBand/RoCE HCA drivers
- `rdma_rxe` — Soft-RoCE (RoCEv2 over any Ethernet NIC)

## Notes

Userspace RDMA verbs libraries (`rdma-core`: `libibverbs`, `librdmacm`) and tools are not
included; this extension provides the kernel-side drivers only. In-kernel RDMA consumers
(e.g. NVMe-oF/RDMA) work with these modules directly. To flash/manage Mellanox firmware,
pair this with the `mellanox-mstflint` extension.
