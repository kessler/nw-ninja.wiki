Some people might get the following error when they launch nwjs:
```
[15:11:22] Using cache for: linux32
[15:11:22] Create cache folder in /home/d3athmast3r/dev/js/nw-ninja/cache/0.11.5
[15:11:22] Using cache for: linux64
[15:11:22] Launching App
[15:11:22] App exited with code 127
[15:11:22] Finished 'run' after 80 ms
```
Long story short its an nwjs problem in some linux distros. I will try to implement something to automatically fix this, but in the meanwhile [@techfort](https://github.com/techfort) did some research and found a workaround:
https://github.com/nwjs/nw.js/wiki/The-solution-of-lacking-libudev.so.0

Also see this open [issue #2](https://github.com/kessler/nw-ninja/issues/2)
