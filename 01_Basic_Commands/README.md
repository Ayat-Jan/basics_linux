# Basic Linux commands

Run these in a disposable Ubuntu workspace. After removing the file, leave the folder before removing it. `man ls` opens a manual; press q to leave. `exit` closes the shell.

```bash
mkdir -p ~/linux-lab
cd ~/linux-lab
pwd
ls
cd ~
cd ..
cd ~/linux-lab
mkdir folder_name
cd folder_name
touch file_name.txt
echo "This is my try at Linux." > file_name.txt
cat file_name.txt
ls -l
rm file_name.txt
cd ..
rmdir folder_name
clear
```
Expected: cat prints the entered sentence; the temporary folder is removed.
