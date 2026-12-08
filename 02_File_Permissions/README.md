# File permissions

```bash
touch file_name.txt
chmod +x file_name.txt
ls -l file_name.txt
chmod 775 file_name.txt
ls -l file_name.txt
chmod 444 file_name.txt
ls -l file_name.txt
nano file_name.txt
chmod 644 file_name.txt
```
Read = 4, write = 2, execute = 1. Expected: 775 gives rwxrwxr-x; 444 gives r--r--r--. As a normal user, saving to the read-only file should fail (an editor may offer replacement or override).
