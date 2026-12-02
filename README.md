# 🧹 Proxmox Backup Server: Resolving a blocked Garbage Collection

## 🔍 Context

The **Garbage Collector (GC)** of Proxmox Backup Server (PBS) was blocked with the message:

```
Error: marking used chunks failed: unexpected error on datastore traversal: Bad message (os error 74)
```

The interface indicated:

* `Pending Data`: **\~50 GiB**
* Impossible to run the GC
* Silent failure of the scheduling, even when forcing the job
* `Bad Request (400)` error when modifying through the PBS interface because of a misinterpreted `datastore.cfg` (commented line not taken into account).

---

## ⚒️ Cause identified

A **partial corruption of the file system** on the mounted volume (`/mnt/ssd4to`) prevented the GC from correctly accessing the chunks and indexes. This caused:

* An invalid reading of the `.fidx` or `.didx` files
* System errors of the "Bad message" type
* A GC blocked in phase 1 (mark used chunks)

---

## ✅ Solution applied

### 1. Putting the datastore in maintenance

```bash
proxmox-backup-manager datastore update marechal-pve --maintenance-mode offline
```

This mode prevents any read/write operation during the repairs.

---

### 2. Stopping the PBS services

```bash
systemctl stop proxmox-backup
systemctl stop nfs-server  # si utilisé
```

---

### 3. Checking the use of the mount

```bash
lsof +f -- /mnt/ssd4to
fuser -vm /mnt/ssd4to
```

---

### 4. Unmounting the volume

```bash
umount /mnt/ssd4to
```

---

### 5. Repairing the file system

```bash
fsck -f -v /dev/sdb1
```

✅ Several inodes optimized, file system marked as **modified successfully**.

---

### 6. Remounting the volume

```bash
mount /mnt/ssd4to
```

Then restart of PBS:

```bash
systemctl start proxmox-backup
```

---

## 🔄 New run of the Garbage Collection

The GC was restarted successfully:

```bash
proxmox-backup-client garbage-collect --repository marechal-pve
```

Result:

```
Removed garbage: 135.322 GiB
Removed chunks: 52204
Pending removals: 39.853 MiB
Leftover bad chunks: 2
```

🎉 **Problem solved**: the `Pending Data` dropped back to \~40 MiB.

---

## ⚙️ Recommended tuning options

From the PBS interface > Datastore > Options:

```
Chunk Order: inode
Sync Level: filesystem
GC Access-Time Cutoff: 1445 (24h 5min)
GC Cache Capacity: 1048576
```

---

## 💡 Recommendations

* Always run an `fsck` if the GC fails in an incomprehensible way.
* Monitor the size of the `Pending Data`.
* Make sure that `maintenance-mode` is enabled **before any disk repair**.
* Do not comment out invalid lines in `/etc/proxmox-backup/datastore.cfg`, they cause a `Bad Request`.
