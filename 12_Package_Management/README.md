# APT and DPKG

Use Ubuntu VM.

```bash
sudo apt update
sudo apt install vlc
sudo apt remove vlc
sudo apt purge vlc
dpkg -l
```
`sudo apt upgrade` upgrades installed packages; review changes first. For a small DPKG demo (if tree is not already installed):
```bash
apt download tree
sudo dpkg -i ./tree_*.deb
dpkg -l tree
sudo dpkg -r tree
```
Expected: package installation/removal status. Package availability and dependencies may vary.
