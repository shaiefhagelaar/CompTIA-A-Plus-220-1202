# CompTIA A+ 220-1202 Study Guide: File Systems

File systems are the methods and data structures that an operating system uses to control how data is stored and retrieved. Without a file system, information placed in a storage medium would be one large body of data with no way to tell where one piece of information stops and the next begins.

---

## 1. Windows File Systems

### **NTFS (New Technology File System)**
The default file system for modern Windows operating systems (NT, 2000, XP, and later).
* **Features:**
    * **Security:** Support for local file and folder-level permissions (ACLs).
    * **Quotas:** Limits disk space usage per user.
    * **Compression:** Built-in file-level compression.
    * **Encryption:** Encrypting File System (EFS).
    * **Journaling:** Keeps a log of changes to help recover from crashes.
* **Limits:** Supports volumes up to 8 petabytes and files up to 16 exabytes (theoretically).

### **FAT32 (File Allocation Table 32)**
An older file system primarily used for compatibility and small storage devices.
* **Features:** High compatibility across almost all operating systems (Windows, Linux, macOS).
* **Limits:** * **Max File Size:** 4 GB.
    * **Max Volume Size:** 2 TB (though Windows native formatting tool limits this to 32 GB).

### **exFAT (Extended File Allocation Table)**
Designed specifically for flash drives (SD cards, USB sticks) to bridge the gap between FAT32 and NTFS.
* **Features:** Lacks the overhead of NTFS (no journaling/permissions) but removes the file size limits of FAT32.
* **Limits:** Supports files larger than 4 GB.

---

## 2. macOS File Systems

### **APFS (Apple File System)**
The modern default for macOS (High Sierra and later), iOS, and iPadOS.
* **Features:** Optimized for Flash/SSD storage, strong encryption, and "space sharing" (multiple partitions sharing the same pool of free space).

### **HFS+ (Hierarchical File System Plus)**
Also known as **Mac OS Extended**. The legacy file system for older Macs.
* **Features:** Journaling and support for large files; largely replaced by APFS on modern hardware.

---

## 3. Linux File Systems

### **ext3 (Third Extended File System)**
An older Linux file system that introduced **journaling** to the original ext2 system.

### **ext4 (Fourth Extended File System)**
The current standard for most Linux distributions.
* **Features:** Improved performance and reliability over ext3. Supports volumes up to 1 EB (Exabyte) and files up to 16 TB.

---

## 4. Optical and Network File Systems

| System     | Description |

| **CDFS**   | Compact Disc File System. A legacy standard for data on optical discs (ISO 9660). |
| **NFS**    | Network File System. Used to access files over a network as if they were on local storage (common in Linux/Unix). |

---

## 5. Comparison Summary

| Feature           | FAT32       | NTFS       | exFAT       | ext4 |

| **Max File Size** | 4 GB        | 16 EB      | 16 EB       | 16 TB |
| **Max Partition** | 2 TB        | 8 PB       | 128 PB      | 1 EB |
| **Journaling**    | No          | Yes        | No          | Yes |
| **Permissions**   | No          | Yes        | No          | Yes |
| **Best Use**      | Legacy/USB  | Windows OS | Large Flash | Linux OS |

---
