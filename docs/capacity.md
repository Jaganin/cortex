# Disk capacity runbook

Reference for the capacity alerts raised on Cortex (see issue #54). Nothing here is
automated: **no file is ever deleted by a script or an agent**. Validation, merge and
deployment stay with the human.

## Watched volumes

| Volume | Mount | Last reading (2026-12-08) | Notes |
|---|---|---|---|
| Synology Media share | `/mnt/synology/Media` (`//192.168.1.5/Media`) | 90 % (1.8 TB / 2.0 TB, 224 GB free) | Media + Arr backups synced into `Backups/arr/` |
| Cortex root | `/` | 83 % (17 GB free) | Docker images/volumes, logs |

Dashboard: the Homepage widgets show `/` on Cortex and `/volume1` on the Synology (Glances).
The `Media` share is a subfolder of that volume, so the Synology widget reflects its fill level.

## Procedure when a volume passes 85-90 %

1. **Measure**: `df -h /mnt/synology/Media /`, then `du -xh --max-depth=2 <mount> | sort -h | tail -30`.
   Record the figure and date to establish a growth rate (none has been established yet).
2. **Inventory** what can move or go (completed downloads, duplicates, old media), and
   review backup retention in `Backups/arr/`.
3. **Decide with the human**: move data to another volume, extend capacity, or purge.
4. **Before any move/deletion**: keep an inventory and a verified, restorable copy of
   backup directories and application data (treat them as loss-sensitive).
5. **Afterwards**: re-run `df -h`, check the Arr archives are present in `Backups/arr/`,
   and check the result of the next backup cycle.

## Cortex root (83 %)

Start with `docker system df` and `journalctl --disk-usage`. Reclaiming space
(`docker image prune`, vacuuming the journal) is a write operation: propose it in a ticket.
