To run far2l and collect maximum debug logs, open terminal and define following environment variables:
```
export FAR2L_STD=/path/to/log
export NETROCKS_VERBOSE=9
```
..then start far2l from that terminal, logs will be written into /path/to/log
also its possible to dump logs directly to terminal specifying - (dash) instead of path to log file, but this way will not work correctly if you gonna use TTY version of far2l or run far2l through `open` command under MacOS.
