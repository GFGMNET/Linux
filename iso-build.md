# ISO build: OK - ISO built

| | |
|---|---|
| Branch | `main` |
| Commit | `cf18059` |
| Started by | schedule |
| Time (UTC) | 2026-12-03 08:00 |
| Prepare | success |
| Build | success |
| Release | success |
| ISO | arch-profiles-installer-2026.12.03.iso |
| Full log | https://github.com/GFGMNET/Linux/actions/runs/47061455289 |

## Last 80 lines of the build log

```
Unrecognised xattr prefix system.posix_acl_default

[===========================================================|] 83415/83415 100%

Exportable Squashfs 4.0 filesystem, xz compressed, data block size 1048576
	compressed data, compressed metadata, compressed fragments,
	compressed xattrs, compressed ids
	duplicates are removed
Filesystem size 1084538.09 Kbytes (1059.12 Mbytes)
	48.89% of uncompressed filesystem size (2218218.43 Kbytes)
Inode table size 688210 bytes (672.08 Kbytes)
	19.86% of uncompressed inode table size (3464592 bytes)
Directory table size 913634 bytes (892.22 Kbytes)
	33.74% of uncompressed directory table size (2707468 bytes)
Xattr table size 78 bytes (0.08 Kbytes)
	97.50% of uncompressed xattr table size (80 bytes)
Number of duplicate files found 7452
Number of inodes 99208
Number of files 78662
Number of fragments 1483
Number of symbolic links 13624
Number of device nodes 0
Number of fifo nodes 0
Number of socket nodes 0
Number of directories 6922
Number of hard-links 2422
Number of ids (unique uids + gids) 19
Number of uids 9
	root (0)
	unknown (964)
	unknown (110)
	unknown (968)
	tss (971)
	unknown (34)
	unknown (32)
	systemd-imds (977)
	systemd-timesync (972)
Number of gids 18
	root (0)
	uuidd (970)
	unknown (40)
	network (90)
	unknown (110)
	unknown (102)
	ftp (11)
	tty (5)
	dbus (81)
	utmp (996)
	games (50)
	unknown (968)
	tss (971)
	unknown (34)
	unknown (32)
	systemd-imds (977)
	systemd-timesync (972)
	systemd-journal (981)
[mkarchiso] INFO: Creating checksum file for self-test...
[mkarchiso] INFO: Done!
[mkarchiso] INFO: Creating ISO image...
xorriso 1.5.8.pl02 : RockRidge filesystem manipulator, libburnia project.

xorriso : NOTE : Environment variable SOURCE_DATE_EPOCH encountered with value 1796284331
Drive current: -outdev 'stdio:/__w/Linux/Linux/out/arch-profiles-installer-2026.12.03-x86_64.iso'
Media current: stdio file, overwriteable
Media status : is blank
Media summary: 0 sessions, 0 data blocks, 0 data, 81.4g free
Added to ISO image: directory '/'='/tmp/archprofiles-iso/work/iso'
xorriso : UPDATE :     110 files added in 1 seconds
xorriso : UPDATE :     110 files added in 1 seconds
xorriso : NOTE : Copying to System Area: 432 bytes from file '/tmp/archprofiles-iso/work/iso/boot/syslinux/isohdpfx.bin'
libisofs: NOTE : Automatically adjusted MBR geometry to 1019/73/32
libisofs: NOTE : Aligned image size to cylinder size by 479 blocks
xorriso : UPDATE :  8.65% done
ISO image produced: 650920 sectors
Written to medium : 650920 sectors at LBA 0
Writing to 'stdio:/__w/Linux/Linux/out/arch-profiles-installer-2026.12.03-x86_64.iso' completed successfully.

[mkarchiso] INFO: Done!
1.3G	/__w/Linux/Linux/out/arch-profiles-installer-2026.12.03-x86_64.iso
[1;34m==>[0m Done: /__w/Linux/Linux/out/arch-profiles-installer-2026.12.03.iso (1.3G)
```
