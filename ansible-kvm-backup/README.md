# RHEL 8 and 9 KVM configuration backups

Run this playbook on a Linux or macOS Ansible controller with tar and SSH access to the hypervisors. It reads the system libvirt connection (qemu:///system) without stopping guests.

## Set up

On each host, provide sudo access to root, virsh (libvirt-client), GNU tar, gzip, Bash and a Python interpreter supported by your installed ansible-core. On RHEL 8 in particular, you may need a newer Python alongside the system interpreter. Set ansible_python_interpreter in inventory to its installed path if needed.

Create a private inventory outside the repository, for example ~/kvm.ini.

```ini
[kvm_hosts]
kvm01 ansible_host=kvm01.example.com ansible_user=backup
kvm02 ansible_host=kvm02.example.com ansible_user=backup
```

Replace the example hosts and user, verify SSH host keys, then run from this directory. Add -K if sudo needs a password.

```sh
ansible-playbook -i ~/kvm.ini backup.yml --limit kvm01
ansible-playbook -i ~/kvm.ini backup.yml
```

The default destination is ~/kvm-backups on the controller. Override it with `-e backup_root=/srv/backups/kvm`. Use a dedicated directory because the playbook sets its permissions to 0700. Each host gets a new directory with the inventory name, UTC timestamp and a random suffix, for example `kvm01-20261217T020000Z-8mtdh7k2/config.tar.gz`.

**Keep backups on encrypted, access-controlled storage.** The archives are gzip compressed, unencrypted and owner-readable/writable (0600). They can contain private keys, password hashes and guest credentials. Keep them out of source control.

## Browse uncompressed XML

Each run also saves individual guest XML files on the controller. Open `guests/index.tsv` to find the UUID for a guest name. The controller copies the XML and index from the downloaded archive without another connection to the host. The host's /etc stays archived.

```text
config.tar.gz
luns.txt
guests/
  index.tsv
  persistent/<uuid>.xml
  live/<uuid>.xml
```

The XML files can contain credentials. They have owner-only permissions (0600) and need the same protection as the archive.

## Contents and checks

- `guests/index.tsv` maps UUIDs to guest names.
- `guests/persistent/` contains the next-boot XML for all persistent guests, including stopped guests. Use these definitions when planning a restore.
- `guests/live/` captures active XML, including transient guests. It may include runtime-only settings.
- `etc/` contains the hypervisor's /etc with ownership, ACLs, extended attributes and SELinux labels recorded by GNU tar.

This excludes guest disks, guest filesystems, RAM, external firmware state and other data outside /etc. The capture is sequential. Avoid changing guest definitions during a run.

The playbook checks the transfer checksum and looks for the guest index and etc/passwd in the downloaded tarball. Inspect an archive without extracting it over a running system.

```sh
tar -tzf /path/to/config.tar.gz
tar -xOzf /path/to/config.tar.gz guests/index.tsv
```

## Periodic use

After testing noninteractive SSH and privilege escalation, adapt this controller crontab entry for a daily run at 02:00 local time. Use the actual absolute paths on your controller.

```cron
0 2 * * * /usr/bin/ansible-playbook -i /home/backup/kvm.ini /opt/ansible-test/ansible-kvm-backup/backup.yml
```

Monitor failures and disk usage. No backups expire automatically. Allow space in /var/tmp on each host and memory for Ansible's privileged fetch. Incomplete controller directories end in .partial. Remote temporary files are removed on normal completion and handled task failures. Check for leftover /var/tmp/kvm-backup-* directories after connection loss or interruption.

## View guest LUNs

Open `luns.txt` beside each completed archive or run `tar -xOzf config.tar.gz guests/luns.txt` in its directory. Example with illustrative identifiers follows.

```text
database01
  vda -> /dev/mapper/database01_root  WWID=360000000000000000000000000000001
  vdb -> /dev/mapper/database01_data  WWID=360000000000000000000000000000002

web01
  sda -> /dev/dm-7  alias=web01_root  WWID=360000000000000000000000000000003
```

Each line shows the libvirt disk target and configured host path. The report uses persistent XML first, shows a separate live list when mappings differ and labels transient guests. It includes direct block disks (device disk or lun), which can also be local disks or logical volumes. It excludes file images, storage pool references and PCI or SCSI hostdev passthrough.

The host uses python3 or /usr/libexec/platform-python to read XML and Linux sysfs. Multipath WWIDs come from the current device-mapper UUID. Missing devices retain their configured paths. Unknown WWIDs are never guessed. The report does not query the array for volume names or numeric LUN IDs.
