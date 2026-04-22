# Timeless

Timeless is a set of Linux loadable kernel modules and small ioctl clients for
updating file timestamps on mounted filesystems. It currently supports ext4,
btrfs, and XFS targets without unmounting the filesystem.

Supported timestamp fields:

| Filesystem | Device | Tool | Fields |
|---|---|---|---|
| ext4 | `/dev/ext4_timestomp` | `ext4ts_ctl` | `atime`, `mtime`, `ctime`, `crtime` |
| btrfs | `/dev/btrfs_timestomp` | `btrfsts_ctl` | `atime`, `mtime`, `ctime`, `btime` |
| XFS | `/dev/xfs_timestomp` | `xfsts_ctl` | `atime`, `mtime`, `ctime`, `btime` |

## Safety and Scope

This project modifies filesystem metadata from kernel space. Use it only on
systems and filesystems you own or are explicitly authorized to test. Loadable
kernel modules can crash or corrupt a system if they are built for the wrong
kernel, used against unsupported filesystem versions, or interrupted at the
wrong time.

Recommended practice:

- Test in a VM or disposable loopback filesystem first.
- Back up important data before loading any module.
- Prefer path mode (`--path`) over inode mode.
- Do not use this on production systems unless you have reviewed the code and
  accepted the operational risk.

## Requirements

- Linux 6.1 or newer.
- Kernel headers matching the running kernel.
- `gcc` and `make`.
- `pahole` from the `dwarves` package for birth-time offset detection.
- Root privileges to load modules and access the misc devices.
- `e2fsprogs`, `btrfs-progs`, and `xfsprogs` for the end-to-end test suites.

Example package install:

```bash
# Debian / Ubuntu
sudo apt install build-essential linux-headers-$(uname -r) dwarves e2fsprogs btrfs-progs xfsprogs

# Fedora
sudo dnf install gcc make kernel-devel dwarves e2fsprogs btrfs-progs xfsprogs
```

## Build

```bash
make
```

This builds:

- `ext4_timestomp.ko`, `btrfs_timestomp.ko`, `xfs_timestomp.ko`
- `ext4ts_ctl`, `btrfsts_ctl`, `xfsts_ctl`

Useful targets:

```bash
make modules
make ext4_ctl
make btrfs_ctl
make xfs_ctl
make clean
```

## Load and Unload

```bash
sudo insmod ext4_timestomp.ko
sudo rmmod ext4_timestomp

sudo insmod btrfs_timestomp.ko
sudo rmmod btrfs_timestomp

sudo insmod xfs_timestomp.ko
sudo rmmod xfs_timestomp
```

The modules register misc devices with mode `0600`. If your system does not
create the `/dev/*_timestomp` node automatically, the test scripts show how to
create it from `/proc/misc`.

## Usage

Path mode is preferred for all filesystems. When `--path` is provided, the
control tool uses that path as the mount hint unless `--device` is also given.

### ext4

```bash
sudo ./ext4ts_ctl --path /mnt/ext4/example.txt \
  --atime 1609459200 --mtime 1609459200 --ctime 1609459200 --crtime 1609459200 \
  --nsec 0
```

Copy timestamps from a donor file:

```bash
sudo ./ext4ts_ctl --path /mnt/ext4/receiver.txt \
  --donor-path /mnt/ext4/donor.txt
```

Legacy inode mode is still available for ext4:

```bash
sudo ./ext4ts_ctl --device /dev/sda1 --inode 42 --donor 17
```

### btrfs

```bash
sudo ./btrfsts_ctl --path /mnt/btrfs/example.txt \
  --ctime 1609459200 --mtime 1609459200 --btime 1609459200 \
  --nsec 0
```

Copy timestamps from a donor file:

```bash
sudo ./btrfsts_ctl --path /mnt/btrfs/receiver.txt \
  --donor-path /mnt/btrfs/donor.txt
```

Inode mode is supported for compatibility but may fail when the inode is not
cached. Prefer `--path`.

### XFS

```bash
sudo ./xfsts_ctl --path /mnt/xfs/example.txt \
  --ctime 1609459200 --mtime 1609459200 --btime 1609459200 \
  --nsec 0
```

Copy timestamps from a donor file:

```bash
sudo ./xfsts_ctl --path /mnt/xfs/receiver.txt \
  --donor-path /mnt/xfs/donor.txt
```

Inode mode is supported for compatibility but may fail when the inode is not
cached. Prefer `--path`.

## Timestamp Precedence

For each timestamp field:

| Explicit argument | Donor given | Result |
|---|---|---|
| yes | yes or no | explicit value and explicit/random nanoseconds |
| no | yes | donor value, including donor nanoseconds |
| no | no | unchanged |

`--dry-run` is available in the control tools to print the request without
calling the kernel ioctl.

## Birth-Time Support

Birth-time fields live in filesystem-private inode structures, not in the VFS
`struct inode`. The Makefile uses `pahole` and BTF data to detect private
structure offsets at build time.

Detection sources:

- `/sys/kernel/btf/vmlinux`
- `/boot/vmlinux-$(uname -r)`
- `/sys/kernel/btf/xfs` for XFS module BTF

If offsets cannot be detected, VFS timestamp updates can still build, but
birth-time support for that filesystem may be disabled or return
`EOPNOTSUPP`.

## Tests

The test scripts create disposable loopback filesystems, load the matching
module, exercise timestamp updates, and clean up after themselves.

```bash
sudo ./test_ext4_timestomp.sh
sudo ./test_btrfs_timestomp.sh
sudo ./test_xfs_timestomp.sh
```

Options:

```bash
sudo ./test_ext4_timestomp.sh --keep-artifacts
sudo ./test_ext4_timestomp.sh --skip-build
sudo ./test_ext4_timestomp.sh --skip-load
```

## Repository Layout

| File | Purpose |
|---|---|
| `ext4_timestomp.c` | ext4 kernel module |
| `btrfs_timestomp.c` | btrfs kernel module |
| `xfs_timestomp.c` | XFS kernel module |
| `timestomp_kmod_common.h` | shared kernel helpers |
| `ext4ts.h`, `btrfsts.h`, `xfsts.h` | ioctl ABI headers |
| `ext4ts_ctl.c` | ext4 userspace ioctl client |
| `btrfsts_ctl.c`, `xfsts_ctl.c` | btrfs and XFS clients |
| `path_timestomp_ctl_template.h` | shared btrfs/XFS client implementation |
| `test_*_timestomp.sh` | root-required loopback integration tests |
| `Makefile` | Kbuild and userspace build targets |

## CI

The included GitHub Actions workflow performs source-level checks that do not
require loading kernel modules:

- Build userspace tools with `make ext4_ctl btrfs_ctl xfs_ctl`.
- Check shell syntax for the integration test scripts.

Full module builds and integration tests are kernel- and host-dependent and
should be run manually in a suitable VM.

## License

The kernel modules are licensed under `GPL-2.0-only` as declared by their SPDX
headers and `MODULE_LICENSE("GPL")` metadata. See [LICENSE](LICENSE).
