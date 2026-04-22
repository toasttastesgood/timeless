# Contributing

Contributions should be tested in a VM or disposable loopback filesystem before
submission. Kernel-facing changes should keep the ioctl ABI stable unless the
README and userspace clients are updated at the same time.

Before submitting changes, run:

```bash
make ext4_ctl btrfs_ctl xfs_ctl
bash -n test_ext4_timestomp.sh test_btrfs_timestomp.sh test_xfs_timestomp.sh
```

For kernel module behavior, also run the relevant root-required integration
test:

```bash
sudo ./test_ext4_timestomp.sh
sudo ./test_btrfs_timestomp.sh
sudo ./test_xfs_timestomp.sh
```

Do not include generated build outputs such as `*.ko`, `*.o`, `*.mod.c`, or
compiled control binaries in commits.
