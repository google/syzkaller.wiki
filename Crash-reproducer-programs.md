It is useful to provide reproducer programs in bug reports. Process of creating reproducer programs for syzkaller bugs in not automated yet (see https://github.com/google/syzkaller/issues/4).

Crash logs created in manager workdir crashes dir contain programs executed just before a crash. In parallel execution mode (when "procs" parameter in manager config is set to value larger than 1), program that caused the crash does not necessary immediately precedes it; the guilty program can be somewhere before.
The are two tools that can help you identify and minimize the program that causes a crash: ```tools/execprog``` and ```tools/prog2c```.

```tools/execprog``` executes a single syzkaller program or a set of programs in various modes (once or loop indefinitely; in threaded/collide mode (see below), with or without coverage collection). You can start by running all programs in the crash log in a loop to check that at least one of them indeed crashes kernel: ```./execprog -executor=./executor -loop -procs=16 -cover=0 crash-log```. Then try to identify the single program that causes the crash, you can test programs with ```./execprog -executor=./executor -loop -procs=16 -cover=0 file-with-a-single-program```.

Once you have a single program that causes the crash, try to minimize it by removing individual syscalls from the program (you can comment out single lines with # at the beginning of line). Again, test minimization with execprog tool.

