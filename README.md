# Linux and OS Practicals

A VS Code-ready lab project based on the supplied Linux Basics syllabus. Open this folder in VS Code. Each numbered folder contains instructions and/or source code.

## Environment
Use an Ubuntu VM on Mac (UTM, with Ubuntu architecture matching your Mac). WSL is Windows-only. macOS can run many Bash and POSIX C examples but not all Linux administration commands. In Ubuntu install tools with `sudo apt update` and `sudo apt install build-essential gdb manpages-dev vim nano git`. Copy the project into Ubuntu to execute Linux-specific labs.

## Evidence
Expected results in the guides are illustrative, not recorded executions. Save your own terminal output or screenshots in the relevant folder if required. Do not publish passwords, account databases or sensitive network details.

## Upload to GitHub
Create an empty GitHub repository, open the VS Code terminal in this project, then run:
```bash
git init
git add .
git commit -m "Add Linux OS practicals"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```
Replace placeholders with your repository URL. Authenticate when prompted.

## Adaptations
Fixed the missing quote in the menu script, corrected directory removal order and used safe test process IDs. Added bounded ping and observable scheduling logs. Administrative labs are intended for a disposable Ubuntu VM.
