# cpre308project1
cpre308project1 Group 16
This project implements a simplified UNIX shell named `mysh`. The shell supports a Read-Eval-Print Loop (REPL), built-in commands, execution of external programs, I/O redirection, and bonus support for single-pipe command chaining.

## Group Member Name:
Tian Jun Teoh
Austin Nguyen
Matthew Smosna

## Stages Complete:
- Stage 1 
- Stage 2
- Stage 3
- Bonus Stage Single pipe implemented

## Known Limitation:
- While the shell meets the project requirements, the following limitations exist in the current implementation:
Single Pipe Only: The bonus pipe implementation supports exactly one pipe (cmd1 | cmd2). It does not support chaining multiple pipes (e.g., cmd1 | cmd2 | cmd3).
- No Background Execution: The shell does not support running processes in the background
- No Signal Handling: The shell does not currently handle signals like SIGINT (Ctrl+C) gracefully; it relies on the default signal disposition.

## Pipe Description:
- The implementation utilizes a single pipe() system call to create an inter-process communication channel. The parent process spawns two child processes: the left child redirects its standard output to the pipe's write end, while the right child redirects its standard input from the pipe's read end. The parent process closes both ends of the pipe descriptor to allow proper EOF signaling and waits for both children to terminate.