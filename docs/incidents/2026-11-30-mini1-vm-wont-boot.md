# 2026-11-30: k3s-mini1 VM froze, then wouldn't boot

**Impact:** k3s-mini1 was out of the cluster from Nov 30 (noticed at 22:04) to Dec 2 at 12:45.
Authentik and life-dashboard were down the whole time, because their data lives only on mini1, and
Flux applied nothing once two Helm upgrades failed. No data lost.

## What happened

1. The k3s-mini1 VM stopped responding: Lima showed it `Running`, but `limactl shell` exited 255
   and the API refused connections on port 6443
2. `limactl stop -f`, then a restart of the mini1 Mac, killed the VM without a shutdown. That
   corrupted the root filesystem's orphan inode list (the list of files being deleted)
3. On every boot after that, the initramfs fsck found an error it doesn't repair on its own and
   stopped at an `(initramfs)` prompt on `tty1`. The VM sat at 0% CPU with an empty `serialv.log`
4. After the Mac restarted, no user was logged in, so the autostart LaunchAgent didn't start the
   VM. Over SSH, `limactl start` failed with `launchctl` exit status 125, and
   `limactl start --foreground` didn't start socket_vmnet and failed on
   `socket_vmnet.bridged: no such file or directory`
5. The `infisical-operator` and `infisical` HelmRelease upgrades timed out waiting for pods on
   mini1 and stopped retrying (`RetriesExceeded`). `infrastructure` stayed not Ready, which blocked
   `infra-configs` and `apps`
6. A read-only `e2fsck -n` of the VM's disk, run from a Docker container on the Mac, found the
   corrupted orphan list. `e2fsck -fy` repaired it, the VM booted, and resetting the two
   HelmReleases let Flux catch up

## Root causes

- Unknown: why the VM froze in the first place
- A force stop can leave ext4 errors that Ubuntu's boot-time fsck won't repair
- The kernel logs to `tty1` and `ttyAMA0` (`console=tty1 console=ttyAMA0`), but Lima on vz writes
  only `hvc0` to `serialv.log`, so the fsck prompt never showed up in a log
- Authentik's database and life-dashboard's volume have no copy off mini1
  ([PLAN](../../PLAN.md#to-do))

## Fixes

None to the setup yet. The recovery steps are in [nodes](../nodes.md#troubleshooting).

## Lessons

- If a VM shows `Running` but never comes back, check its disk with a read-only `e2fsck -n` before
  forcing more restarts
- The Lima VMs start through a LaunchAgent, so after a Mac restart someone has to log in on the Mac
