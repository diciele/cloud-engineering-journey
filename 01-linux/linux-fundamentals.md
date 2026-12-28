# Linux Fundamentals — Lab 01

## Environment

- Windows Subsystem for Linux (WSL 2)
- Ubuntu
- Bash

## Objectives

- Understand the Linux filesystem.
- Navigate and manage files and directories.
- Understand permissions, users and groups.
- Manage running processes.
- Install packages.
- Perform basic system troubleshooting.

## Commands Practiced

### Navigation

- pwd
- cd
- ls
- ls -l
- ls -a

### File Management

- mkdir
- touch
- echo
- cat
- cp
- mv
- rm

### Permissions and Users

- chmod
- whoami
- id
- groups

### Process Management

- ps
- top
- jobs
- kill
- sleep

### Package Management

- sudo apt update
- sudo apt install tree
- tree

## Troubleshooting Experience

### Incorrect command option

I initially used `ls a` instead of `ls -a`.

I learned that command options require the correct
syntax and that `-a` displays hidden files.

### Permission denied

While moving a backup file, I used `/backups`
instead of `backups/`.

I learned the difference between absolute and
relative paths and resolved the issue without sudo.

### Invalid jobs option

I used the number 1 instead of the lowercase
letter L in `jobs -l`.

I learned how to display background jobs
and their process IDs.

## What I Learned

This lab helped me understand how Linux manages
files, directories, permissions, users and processes.

These skills provide a foundation for managing
Linux-based cloud servers and AWS EC2 instances.
