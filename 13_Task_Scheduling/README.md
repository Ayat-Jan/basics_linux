# Cron and at

```bash
sudo apt install cron at
sudo systemctl enable --now cron atd
crontab -e
```
Add this line to schedule a daily task at 8 AM:
```cron
0 8 * * * echo "Good Morning" >> "$HOME/cron-demo.log"
```
Run `crontab -l` to verify. To schedule a one-time task:
```bash
at now + 1 minute
```
At the prompt enter `echo "One-time task" >> "$HOME/at-demo.log"` then Ctrl+D. Run `atq` and later `cat ~/at-demo.log`. `atrm JOB_ID` removes a pending job. Remove only your demo cron line with `crontab -e`; `crontab -r` removes all entries. Expected: scheduled jobs appear and logs are written when due.
