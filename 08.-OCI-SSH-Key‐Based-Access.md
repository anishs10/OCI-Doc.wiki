# OCI SSH Key-Based Access

## 1. SSH Authentication Model in OCI

Oracle Cloud Infrastructure enforces **key-based SSH authentication** by default.

- Password-based SSH login is **disabled** on newly created compute instances.
- Access is granted using **OpenSSH-compatible public keys**.
- The public key is injected into the instance during provisioning.

**Key formats involved:**
- OCI: OpenSSH public key (`id_rsa.pub`)
- PuTTY / MobaXterm: Private key in `.ppk` format

---

## 2. SSH Key Conversion Using PuTTYgen

PuTTY-based clients require keys in `.ppk` format.  
PuTTYgen is used to generate or convert keys.

### 2.1 Launch PuTTYgen

- Press `Win + R`
- Enter `puttygen`
- Press **Enter**

If PuTTY is not installed, download it from the official PuTTY website.

---

### 2.2 Load an Existing PEM Key (Optional)

If a PEM private key already exists:

- Click **Load**
- Select the existing `.pem` private key
- PuTTYgen will import the key for conversion

---

### 2.3 Generate a New SSH Key

<img width="978" height="700" alt="image" src="https://github.com/user-attachments/assets/f01ca77f-2734-4931-9313-ee4c2374c04b" />


Under **Parameters**:
- **Key type:** RSA
- **Key length:** 4096 bits (recommended for stronger security)


Click **Generate** and move the mouse randomly to provide entropy.

---

### 2.4 Save the Keys

- **Save private key**
  - Saves the key in `.ppk` format
  - Used by PuTTY and MobaXterm
- *Save public key*
  - PuTTY format only

<img width="973" height="703" alt="image" src="https://github.com/user-attachments/assets/11dfc1c7-5597-4d25-a657-00f1589f6b54" />

---

### 2.5 Extract OpenSSH Public Key for OCI

The field labeled:

```

Public key for pasting into OpenSSH authorized_keys file

```

Contains the OpenSSH-formatted public key.

- Copy the entire key
- Save it as:

```

id_rsa.pub

````

This key is provided to OCI during instance creation.

---

## 3. SSH Access Using MobaXterm

### 3.1 Connection Parameters

| Parameter | Value |
|--------|------|
| Protocol | SSH |
| Remote Host | Public IP of OCI instance |
| Username | opc |
| Port | 22 |
| Authentication | Private key (.ppk) |

---

### 3.2 Required SSH Settings

- Enable **Specify username**
- Set username to `opc`
- Enable **Use private key**
- Select the `.ppk` file
- Establish the connection

---

## 4. Privilege Escalation and Root Access

<img width="1454" height="878" alt="image" src="https://github.com/user-attachments/assets/c79720f4-bb0e-4f7b-ba5e-fef87e7d0683" />



### 4.1 Switch to Root User

OCI instances allow sudo access from the `opc` user.

```bash
sudo su -
````

---

### 4.2 Set Root Password (Optional)

```bash
passwd root
```

> Note: Weak passwords may trigger dictionary warnings but can still be set.

---

## 5. Enabling Root SSH Login (Optional)

> **Security Warning**
> Enabling direct root SSH access is **not recommended** for production systems.

### 5.1 Modify SSH Configuration

```bash
cd /etc/ssh
cp sshd_config bkp_sshd_config
vi sshd_config
```

Update or add the following entries:

```conf
PasswordAuthentication yes
AllowUsers root
```

Restart SSH service:

```bash
systemctl restart sshd
```

---

## Block Volume Partitioning, LVM Configuration, and Persistent Mount (/u01)

This section documents the **end-to-end procedure** for preparing an attached OCI block volume using:
- MBR partitioning
- LVM (PV, VG, LV)
- ext4 filesystem
- Persistent mounting via `/etc/fstab`

The steps below are executed **after attaching a block volume** to the compute instance.

---

## 1. Switch to Root User

Administrative privileges are required for disk and LVM operations.

```bash
[opc@anish-lab-vcn ~]$ sudo -i
[root@anish-lab-vcn ~]#
````

---

## 2. Verify Attached Disks

List block devices to confirm the newly attached disk.

```bash
[root@anish-lab-vcn ~]# lsblk
```

Output (relevant):

```text
sda                  50G  disk
├─sda1              100M  part /boot/efi
├─sda2                2G  part /boot
└─sda3             44.5G  part
  ├─ocivolume-root 29.5G  lvm  /
  └─ocivolume-oled 15.0G  lvm  /var/oled
sdb                 100G  disk
```

**Observation**

* `sdb` is the newly attached OCI block volume
* It currently has **no partitions**

---

## 3. Partition the Block Volume

Create a primary Linux partition on `/dev/sdb`.

```bash
[root@anish-lab-vcn ~]# fdisk /dev/sdb
```

Key actions performed inside `fdisk`:

* Create DOS (MBR) partition table
* Create *primary partition*
* Use full disk capacity
* Write changes to disk

Result:

```text
Created a new partition 1 of type 'Linux' and of size 100 GiB.
```

---

## 4. Create Physical Volume (PV)

Verify that `/dev/sdb1` is not yet an LVM PV:

```bash
[root@anish-lab-vcn ~]# pvdisplay /dev/sdb1
```

Create the physical volume:

```bash
[root@anish-lab-vcn ~]# pvcreate /dev/sdb1
```

Verify PV creation:

```bash
[root@anish-lab-vcn ~]# pvdisplay /dev/sdb1
```

---

## 5. Create Volume Group (VG)

Create a dedicated volume group for `/u01`.

```bash
[root@anish-lab-vcn ~]# vgcreate vg_u01 /dev/sdb1
```

Verify volume group:

```bash
[root@anish-lab-vcn ~]# vgdisplay vg_u01
```

---

## 6. Create Logical Volume (LV)

Allocate the entire volume group to a single logical volume.

```bash
[root@anish-lab-vcn ~]# lvcreate -l 100%FREE -n lv_u01 vg_u01
```

Verify layout:

```bash
[root@anish-lab-vcn ~]# lsblk
```

Relevant output:

```text
sdb
└─sdb1
  └─vg_u01-lv_u01 100G lvm
```

Device path confirmation:

```bash
[root@anish-lab-vcn ~]# ls -l /dev/mapper/vg_u01-lv_u01
```

---

## 7. Create Filesystem (ext4)

Create an ext4 filesystem on the logical volume.

```bash
[root@anish-lab-vcn ~]# mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```

Filesystem UUID is generated automatically.

---

## 8. Mount the Filesystem

Create mount point:

```bash
[root@anish-lab-vcn ~]# mkdir /u01
```

Mount the logical volume:

```bash
[root@anish-lab-vcn ~]# mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```

Verify mount:

```bash
[root@anish-lab-vcn ~]# df -h
```

Relevant output:

```text
/dev/mapper/vg_u01-lv_u01  98G   24K   93G   1% /u01
```

---

## 9. Configure Persistent Mount (/etc/fstab)

Edit `/etc/fstab`:

```bash
[root@anish-lab-vcn ~]# vi /etc/fstab
```

Add entry:

```fstab
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev  0 0
```

Apply configuration:

```bash
[root@anish-lab-vcn ~]# mount -a
```

Re-verify:

```bash
[root@anish-lab-vcn ~]# df -h
```

---