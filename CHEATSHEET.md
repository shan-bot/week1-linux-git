# Week 1 Cheat Sheet (Linux + Git)

## File & Folder Commands
### ls
List files/folders in current directory.
- `ls -l` = detailed view
- `ls -a` = include hidden files

### cd
Change directory.
- `cd ~` = home
- `cd ..` = up one level

### cp (copy)
Make a duplicate of a file/folder.
- `cp fileA fileB`
- `cp -r folderA folderB` (copy folders)
- `cp -i fileA fileB` (ask before overwrite)

### mv (move/rename)
Move a file OR rename it.
- Rename: `mv old.txt new.txt`
- Move: `mv file.txt folder/`

### rm (remove)
Delete permanently.
- `rm file.txt`
- `rm -i file.txt` (ask confirmation)
- `rm -r folder/` (delete folder recursively — be careful)

### find
Search files/folders by name/type.
- `find lab -type f -name "*.log"`
- `find . -type d -name "day*"`

## Viewing & Searching Text
### cat
Print file contents.
- `cat file.txt`

### less
View file page-by-page (quit with `q`).
- `less file.txt`

### grep
Search text patterns in a file.
- `grep "ERROR" app.log`
- `grep -n "ERROR" app.log` (show line numbers)

### tail
Show last lines of a file.
- `tail -n 20 app.log`
- `tail -f app.log` (follow live logs, stop with Ctrl+C)

## Processes (Running Programs)
### ps
Show running processes.
- `ps aux | head`
- `ps -p <PID> -o pid,cmd`

### top / htop
Live system monitor (like Task Manager).
- `top`
- `htop` (quit with `q`)

### Background job + PID
- `sleep 999999 &` (run in background)
- `echo $!` (PID of last background job)

### kill
Send a signal to stop/control a process.
- `kill <PID>` (SIGTERM: polite stop)
- `kill -9 <PID>` (SIGKILL: force stop if stuck)

## Git Basics
### init / status / add / commit
- `git init`
- `git status`
- `git add .`
- `git commit -m "message"`

### push (after remote is set)
- `git push`
