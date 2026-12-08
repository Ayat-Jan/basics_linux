# User and group management

Use only a disposable Ubuntu VM with no existing ali, ahmad or CSE accounts/groups. Do not run on a shared machine.

```bash
sudo groupadd CSE
sudo useradd -m ali
sudo useradd -m ahmad
sudo passwd ali
sudo passwd ahmad
sudo usermod -aG CSE ali
sudo usermod -aG CSE ahmad
groups ali
groups ahmad
```
Expected: both users belong to CSE. Never record passwords. Other syllabus commands (run separately if needed): `sudo usermod -l newname oldname`, `sudo groupmod -n newgroup oldgroup`, `sudo userdel username`, `sudo groupdel groupname`. `/etc/passwd`, `/etc/group`, `/etc/shadow` store account, group and password-hash information; do not upload their contents. Cleanup test accounts only: `sudo userdel -r ali`, `sudo userdel -r ahmad`, `sudo groupdel CSE`.
