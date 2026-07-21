# Day 4 — Processes & Services

## What is a process?
- A process is a piece of running code executing some task
- Every process has a PID (Process ID) and a PPID (Parent Process ID)
- Parent processes start child processes
- Init process = the first process, not started by anything else

## Systemd
- System service manager, runs as PID 1
- Initializes the OS and manages all background services
- When Linux boots, the kernel finishes its work then calls systemd
- Systemd is responsible for starting ALL other processes in user space

## Fork and Exec
- Fork: clones the current process to create a child, generates a new PID
- Exec: replaces the current process image with a new program, keeps same PID

## Services vs Processes
- A process = any running program
- A service = a process that runs in the background automatically
- systemd manages all services
- systemctl = the tool you use to talk to systemd

## Key commands
- ps aux — show all running processes
- ps ax — show currently running processes
- ps aux | grep nginx — filter processes by name
- ps f — show processes in tree format (shows parent/child relationships)
- kill -15 [PID] — SIGTERM, graceful shutdown (default)
- kill -9 [PID] — SIGKILL, immediate force kill, no cleanup, can corrupt
- kill -2 [PID] — SIGINT, polite termination request
- kill -1 [PID] — SIGHUP, reload config without restarting
- kill -l — list all available signals
- Ctrl+C — terminates a process
- Ctrl+Z — suspends a process
- bg — resume suspended job in background
- fg %2 — bring background job to foreground

## systemctl commands
- sudo systemctl status nginx — check if service is running
- sudo systemctl start nginx — start a service
- sudo systemctl stop nginx — stop a service
- sudo systemctl restart nginx — restart a service

## apt commands
- sudo apt update — refresh package list (like refreshing the app store)
- sudo apt install nginx -y — install nginx, auto-answer yes

## What is nginx?
- A web server (pronounced "engine-x")
- Serves web pages to anyone who connects to the machine
- Used to practice starting/stopping real services

## Lab results
- Installed nginx with sudo apt install nginx -y
- First attempt failed → ran sudo apt update first to refresh package list → worked
- nginx started automatically after install
- Checked status with systemctl → showed active (running) with PID 2015
- nginx master process (PID 2015) spawned 3 worker child processes (2018, 2019, 2020)
- Tried kill -15 2015 without sudo → Operation not permitted
- nginx was started by root so only root can kill it → needed sudo kill -15 2015
- After kill → status showed inactive (dead), ps aux | grep nginx only showed grep itself
- Restarted with sudo systemctl start nginx → back to active (running)

## Key lessons
- Root-owned processes need sudo to kill
- kill -15 (SIGTERM) is the polite way, kill -9 (SIGKILL) is the nuclear option
- Services are just background processes managed by systemd
- apt update before apt install if packages fail to fetch
- ps aux | grep [name] is how you find a specific process fast
