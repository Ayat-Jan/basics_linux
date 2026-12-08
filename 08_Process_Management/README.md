# Process management

Run in Bash on Ubuntu.

```bash
ps
ps -ef
ps aux
ps -u "$USER"
top
```
In top: P sorts CPU, M sorts memory, k requests termination, q quits. Only terminate your own test process.

```bash
sleep 300 &
pid=$!
jobs -l
ps -ef | grep "[s]leep 300"
ps -p "$pid"
kill "$pid"
wait "$pid" 2>/dev/null
ps -p "$pid"
nice -n 10 sleep 300 &
pid=$!
ps -o pid,ni,cmd -p "$pid"
renice 15 -p "$pid"
ps -o pid,ni,cmd -p "$pid"
kill "$pid"
```
Use `kill -9` only if necessary on your own still-running test process. Nice ranges from -20 to 19.

For job control: run `sleep 300`, press Ctrl+Z, run `jobs`, `bg`, `fg`, then press Ctrl+C. Expected: job is suspended, resumed and terminated.
