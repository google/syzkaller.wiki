This page describes how to execute existing syzkaller programs for the purpose of bug reproduction. This way you can replay a single program or a whole execution log with several programs.

1. Setup Go toolchain (if you don't yet have it, you need version 1.5 or higher):
Download latest Go distribution from (https://golang.org/dl/). Unpack it to $HOME/go1.5.
```
$ export GOROOT=$HOME/go1.5
$ export GOPATH=$HOME/gopath
```

2. Download syzkaller sources:
```
$ go get github.com/google/syzkaller/...
```

3. Build necessary syzkaller binaries:
```
$ cd $GOPATH/src/github.com/google/syzkaller
$ make execprog executor
```

4. Copy binaries and the program to test machine:
```
$ scp bin/syz-execprog bin/syz-executor program test@machine
```

5. Run the program on the test machine:
```
$ ./syz-execprog -executor ./syz-executor -cover=0 -repeat=0 -procs=16 program
```

Several useful ```syz-execprog``` flags:
```
  -procs int
    	number of parallel processes to execute programs (default 1)
  -repeat int
    	repeat execution that many times (0 for infinite loop) (default 1)
  -nobody
    	impersonate into nobody (uid 65534) (default true)
  -threaded
    	use threaded mode in executor (default true)
  -collide
    	collide syscalls to provoke data races (default true)
```

If you pass ```-threaded=0 -collide=0```, programs will be executed as a simple single-threaded sequence of syscalls. ```-threaded=1``` forces execution of each syscall in a separate thread, so that execution can proceed over blocking syscalls. ```-collide=0``` forces second round of execution of syscalls when pairs of syscalls are executed concurrently.