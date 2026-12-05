# The Complete Guide to Linux Bash and the Command Line

A practical, example-driven reference that goes from your first command to writing robust scripts. Read it front to back to learn, or jump to a section to look something up.

**How to read the examples**

- Code blocks contain commands you can paste into a terminal. Anything after `#` is a comment.
- `# →` shows what a command prints.
- `<name>` is a placeholder: replace it, angle brackets included, with your own value.
- Examples assume Bash 4.4 or newer with GNU tools, which is what mainstream distributions (Ubuntu, Debian, Fedora, Arch, openSUSE) ship. Check yours with `bash --version`.
- Commands that change the system need administrator rights and are shown with `sudo`.

---

## Table of contents

**Part I — Foundations**

1. [Shell, terminal and Bash](#1-shell-terminal-and-bash)
2. [Anatomy of a command](#2-anatomy-of-a-command)
3. [Getting help](#3-getting-help)
4. [The filesystem and paths](#4-the-filesystem-and-paths)

**Part II — Working with files**

5. [Navigating](#5-navigating)
6. [Creating, copying, moving and deleting](#6-creating-copying-moving-and-deleting)
7. [Viewing and editing files](#7-viewing-and-editing-files)
8. [Wildcards, braces and quoting](#8-wildcards-braces-and-quoting)
9. [Finding files and commands](#9-finding-files-and-commands)

**Part III — Streams and text**

10. [Redirection and pipes](#10-redirection-and-pipes)
11. [Searching with grep](#11-searching-with-grep)
12. [Regular expressions](#12-regular-expressions)
13. [Editing streams with sed](#13-editing-streams-with-sed)
14. [Processing columns with awk](#14-processing-columns-with-awk)
15. [More text tools](#15-more-text-tools)

**Part IV — Managing the system**

16. [Users, groups and sudo](#16-users-groups-and-sudo)
17. [Permissions and ownership](#17-permissions-and-ownership)
18. [Processes and jobs](#18-processes-and-jobs)
19. [System and disk information](#19-system-and-disk-information)
20. [Archives and compression](#20-archives-and-compression)
21. [Networking](#21-networking)
22. [Remote access: ssh, scp, rsync](#22-remote-access-ssh-scp-rsync)
23. [Package management](#23-package-management)
24. [Services and logs](#24-services-and-logs)
25. [Scheduling tasks](#25-scheduling-tasks)
26. [Environment and shell configuration](#26-environment-and-shell-configuration)

**Part V — Bash scripting**

27. [Your first script](#27-your-first-script)
28. [Variables](#28-variables)
29. [Special parameters and arguments](#29-special-parameters-and-arguments)
30. [Expansions](#30-expansions)
31. [Arithmetic](#31-arithmetic)
32. [Input and output](#32-input-and-output)
33. [Conditionals](#33-conditionals)
34. [Loops](#34-loops)
35. [Functions](#35-functions)
36. [Arrays](#36-arrays)
37. [Here-documents](#37-here-documents)
38. [Exit codes and error handling](#38-exit-codes-and-error-handling)
39. [Parsing options](#39-parsing-options)
40. [Debugging](#40-debugging)
41. [Best practices and pitfalls](#41-best-practices-and-pitfalls)
42. [Complete example scripts](#42-complete-example-scripts)

**Part VI — Everyday productivity**

43. [Keyboard shortcuts and history](#43-keyboard-shortcuts-and-history)
44. [Terminal multiplexing with tmux](#44-terminal-multiplexing-with-tmux)
45. [Useful one-liners](#45-useful-one-liners)
46. [Commands that can destroy data](#46-commands-that-can-destroy-data)
47. [Quick reference](#47-quick-reference)
48. [Where to go next](#48-where-to-go-next)

---

# Part I — Foundations

## 1. Shell, terminal and Bash

Three terms get mixed up constantly:

| Term | What it is |
|---|---|
| **Kernel** | The core of the operating system. It manages hardware, memory, processes and files. |
| **Shell** | A program that reads the commands you type and asks the kernel to run them. It is also a programming language. |
| **Terminal** | The window (GNOME Terminal, Konsole, an SSH session) that shows the shell's input and output. |

**Bash** (the Bourne Again SHell) is the default shell on most Linux distributions. Others you may meet: `sh` (the minimal POSIX shell; on Debian and Ubuntu it is really `dash`), `zsh` and `fish`.

```bash
echo "$SHELL"       # your login shell                 # → /bin/bash
echo "$0"           # the shell running right now      # → bash
bash --version      # Bash version
cat /etc/shells     # shells installed on this system
```

The **prompt** tells you where you are and who you are:

```text
alice@laptop:~/projects$
│     │      │         └─ $ = regular user, # = root
│     │      └─ current directory (~ is your home)
│     └─ host name
└─ user name
```

## 2. Anatomy of a command

```text
ls   -l -h   /var/log
│    │       └─ argument: what to act on
│    └─ options (flags): how to behave
└─ command: the program to run
```

A few rules apply everywhere:

- Everything is **case-sensitive**: `ls`, `LS` and `Ls` are three different names.
- Words are separated by **spaces**. A value containing spaces must be quoted: `"my file.txt"`.
- **Short options** are one dash and one letter and can be combined. **Long options** are two dashes and a word.
- `--` means "no more options after this", which lets you handle names that begin with a dash.

```bash
ls -l -a -h                     # three short options
ls -lah                         # the same, combined
ls -l --all --human-readable    # long options
head -n 5 notes.txt             # an option that takes a value
head --lines=5 notes.txt        # long form of the same
rm -- -strange-name.txt         # "--" stops the file name being read as an option
```

### Several commands on one line

| Syntax | Meaning |
|---|---|
| `a ; b` | Run `a`, then `b`, whatever happened |
| `a && b` | Run `b` only if `a` succeeded |
| `a \|\| b` | Run `b` only if `a` failed |
| `a \| b` | Send the output of `a` into `b` (a pipe) |
| `a &` | Run `a` in the background |

```bash
mkdir build && cd build                       # cd only if mkdir worked
ping -c 1 example.com || echo "network down"  # message only on failure
cd /tmp; ls; cd -                             # three commands in sequence
```

A backslash at the end of a line continues the command on the next line:

```bash
rsync --archive --verbose --compress \
      --exclude '.git' \
      ./project/ backup:/srv/project/
```

### What kind of command is it?

Bash looks up a name in this order: alias, function, builtin, then an executable file found in `$PATH`. `type` tells you which one you'll get.

```bash
type cd         # → cd is a shell builtin
type ls         # → ls is aliased to `ls --color=auto'
type grep       # → grep is /usr/bin/grep
type -a echo    # every match: the builtin and /usr/bin/echo
```

## 3. Getting help

```bash
man ls                # full manual page
man 5 passwd          # section 5: the /etc/passwd file format, not the passwd command
man -k "copy files"   # search manual descriptions (same as apropos)
ls --help             # short usage summary; nearly every program supports it
help cd               # help for Bash builtins (cd, read, export, ...)
whatis tar            # one-line description
info coreutils        # longer GNU documentation
```

Inside `man` (which uses the `less` pager): `Space` next page, `b` back, `/word` search, `n` next match, `q` quit.

| Man section | Contents |
|---|---|
| 1 | User commands |
| 2, 3 | System calls and library functions |
| 5 | File formats and configuration files |
| 7 | Overviews and conventions (`man 7 signal`, `man 7 regex`) |
| 8 | System administration commands |

Reading a synopsis such as `cp [OPTION]... SOURCE... DIRECTORY`:

- `[brackets]` are optional.
- `UPPERCASE` or `<angle>` words are values you supply.
- `...` means "one or more".
- `a|b` means "choose one".

The community-maintained `tldr` tool (`tldr tar`) shows a handful of common examples per command and is worth installing.

## 4. The filesystem and paths

Linux has a single directory tree that starts at `/` (the root). Disks, USB sticks and network shares are all attached ("mounted") somewhere inside that tree.

| Directory | Contents |
|---|---|
| `/` | Root of the whole tree |
| `/home` | Users' home directories (`/home/alice`); root's home is `/root` |
| `/etc` | System-wide configuration files |
| `/var` | Data that changes: logs (`/var/log`), caches, mail, databases |
| `/tmp` | Temporary files, usually cleared at reboot |
| `/usr` | Installed programs and libraries (`/usr/bin`, `/usr/lib`, `/usr/share`) |
| `/bin`, `/sbin` | Essential programs (on modern systems, links into `/usr`) |
| `/opt` | Self-contained third-party software |
| `/dev` | Device files (`/dev/sda`, `/dev/null`) |
| `/proc`, `/sys` | Virtual files exposing kernel and process information |
| `/boot` | Kernel and boot loader |
| `/mnt`, `/media` | Mount points for extra and removable drives |
| `/run` | Runtime state since the last boot |

### Paths

| Notation | Meaning |
|---|---|
| `/etc/hosts` | **Absolute** path: starts at `/` |
| `docs/a.txt` | **Relative** path: starts from the current directory |
| `.` | The current directory |
| `..` | The parent directory |
| `~` | Your home directory |
| `~bob` | Bob's home directory |
| `-` | With `cd`: the previous directory |

Files whose names start with a dot (`.bashrc`, `.ssh/`) are **hidden**: `ls` skips them unless you pass `-a`.

---

# Part II — Working with files

## 5. Navigating

```bash
pwd                 # print working directory        # → /home/alice
cd /var/log         # go to an absolute path
cd ../lib           # relative: up one level, then into lib
cd                  # no argument: go home
cd ~/Documents      # a path under home
cd -                # jump back to the previous directory
```

### Listing with `ls`

```bash
ls                  # names only
ls -l               # long format: permissions, owner, size, date
ls -a               # include hidden files
ls -lh              # human-readable sizes (K, M, G)
ls -lt              # newest first
ls -ltr             # oldest first, so the newest ends up next to your prompt
ls -lS              # largest first
ls -R               # recurse into subdirectories
ls -d */            # only directories
ls -ld /etc         # the directory itself rather than its contents
ls *.txt            # only names matching a pattern
```

Reading the long format:

```text
-rw-r--r--  1  alice  staff  4096  Nov 24 10:15  notes.txt
```

| Field | Meaning |
|---|---|
| `-rw-r--r--` | File type (first character) and permissions (see [section 17](#17-permissions-and-ownership)) |
| `1` | Number of hard links |
| `alice` | Owner |
| `staff` | Group |
| `4096` | Size in bytes |
| `Nov 24 10:15` | Last modification time |
| `notes.txt` | Name |

The first character is the type: `-` regular file, `d` directory, `l` symbolic link, `b`/`c` device, `s` socket, `p` named pipe.

### `tree` and the directory stack

```bash
tree -L 2           # show two levels as a tree (install the "tree" package if missing)
tree -a -I '.git'   # include hidden files, ignore .git

pushd /etc          # go to /etc and remember where you came from
pushd /var/log      # go deeper, remember /etc too
dirs -v             # show the remembered stack
popd                # back to /etc
popd                # back to where you started
```

## 6. Creating, copying, moving and deleting

### Create

```bash
touch notes.txt                        # create an empty file (or update its timestamp)
touch a.txt b.txt c.txt                # several at once
mkdir project                          # one directory
mkdir -p project/src/utils             # create missing parents too; no error if it exists
mkdir -p site/{css,js,img}             # three subdirectories in one go
mktemp                                 # create a unique temp file and print its name
mktemp -d                              # the same for a directory
```

### Copy

```bash
cp report.txt report.bak               # copy a file
cp report.txt ~/Documents/             # copy into a directory
cp a.txt b.txt c.txt backup/           # several files into a directory
cp -r src/ src-copy/                   # copy a directory recursively
cp -a /etc/nginx /tmp/nginx.bak        # archive mode: keep permissions, times and links
cp -i a.txt b.txt                      # ask before overwriting
cp -u *.jpg ~/Pictures/                # copy only when the source is newer or missing
cp -v *.conf /tmp/                     # print each file as it is copied
```

### Move and rename

`mv` does both jobs: renaming is moving to a new name.

```bash
mv draft.txt final.txt                 # rename
mv final.txt ~/Documents/              # move
mv *.log logs/                         # move many files
mv -i a.txt b.txt                      # ask before overwriting
mv -n a.txt b.txt                      # never overwrite
mv old-dir new-dir                     # rename a directory
```

### Delete

There is no recycle bin on the command line. Deleted means gone.

```bash
rm notes.txt                           # delete a file
rm -i *.tmp                            # confirm each deletion
rm -r build/                           # delete a directory and everything in it
rm -rf build/                          # same, never ask, ignore missing files
rmdir empty-dir                        # delete a directory only if it is empty
```

A good habit: run `ls` with the same pattern first, then replace `ls` with `rm`.

```bash
ls *.bak            # look at what matches
rm *.bak            # then delete it
```

### Links

```bash
ln -s /opt/app-2.1/bin/app ~/bin/app   # symbolic link: ln -s TARGET LINK_NAME
ln data.csv data-again.csv             # hard link
readlink ~/bin/app                     # where a symlink points
realpath ~/bin/app                     # the final absolute path after following all links
```

| | Symbolic link | Hard link |
|---|---|---|
| What it is | A small file containing a path | A second name for the same data |
| Works for directories | Yes | No |
| Works across filesystems | Yes | No |
| If the original is deleted | The link breaks | The data stays until the last name is removed |

### Path helpers

```bash
basename /var/log/syslog.1     # → syslog.1
dirname  /var/log/syslog.1     # → /var/log
basename report.txt .txt       # → report
```

## 7. Viewing and editing files

```bash
cat notes.txt                  # print a whole file
cat -n notes.txt               # with line numbers
cat part1.txt part2.txt > all.txt   # concatenate files
tac notes.txt                  # print lines in reverse order
less big.log                   # page through a long file
head notes.txt                 # first 10 lines
head -n 20 notes.txt           # first 20 lines
head -n -5 notes.txt           # everything except the last 5 lines
tail -n 50 app.log             # last 50 lines
tail -n +2 data.csv            # from line 2 onward (skip a header row)
tail -f app.log                # follow: keep printing new lines as they arrive
tail -F app.log                # follow, and survive log rotation
sed -n '10,20p' notes.txt      # lines 10 to 20
```

Keys inside `less`:

| Key | Action |
|---|---|
| `Space` / `b` | Page forward / back |
| `g` / `G` | Go to the start / end |
| `/text` / `?text` | Search forward / backward |
| `n` / `N` | Next / previous match |
| `F` | Follow new lines, like `tail -f` (`Ctrl+C` to stop) |
| `q` | Quit |

Useful `less` options: `-N` shows line numbers, `-S` cuts long lines instead of wrapping them.

### Counting and inspecting

```bash
wc notes.txt                   # lines, words, bytes
wc -l notes.txt                # lines only                # → 42 notes.txt
wc -l < notes.txt              # the number alone          # → 42
file photo.jpg                 # guess the type from content, not the extension
stat notes.txt                 # size, permissions, timestamps, inode
stat -c '%s bytes, modified %y' notes.txt
nl notes.txt                   # number the lines
xxd notes.txt | head           # hex dump
```

### Text editors

Two editors are installed almost everywhere.

**nano** is the simple one. The shortcuts are listed at the bottom of the screen (`^` means `Ctrl`): `Ctrl+O` saves, `Ctrl+X` exits, `Ctrl+W` searches.

**vim** is powerful but modal. The survival kit:

| Key | Action |
|---|---|
| `i` | Enter insert mode (type text) |
| `Esc` | Back to normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `/text` | Search |
| `dd` / `u` | Delete a line / undo |

```bash
nano ~/.bashrc
vim +25 script.sh              # open at line 25
```

## 8. Wildcards, braces and quoting

### Wildcards (globbing)

The shell, not the command, replaces a pattern with the matching file names before the command runs.

| Pattern | Matches |
|---|---|
| `*` | Any run of characters, including none |
| `?` | Exactly one character |
| `[abc]` | One of `a`, `b`, `c` |
| `[a-z]`, `[0-9]` | One character in the range |
| `[!abc]` or `[^abc]` | One character that is not listed |
| `**` | Any depth of directories (needs `shopt -s globstar`) |

```bash
ls *.txt                # every .txt file
ls report-?.pdf         # report-1.pdf, report-A.pdf, but not report-10.pdf
ls [A-Z]*               # names starting with a capital letter
ls *.[ch]               # .c and .h files
ls data-[0-9][0-9].csv  # data-00.csv to data-99.csv
ls [!.]*rc              # names ending in "rc" that don't start with a dot

shopt -s globstar
ls **/*.py              # .py files here and in all subdirectories
```

Things to know:

- `*` does not match hidden files. Use `.*` or turn on `shopt -s dotglob`.
- If nothing matches, the pattern is passed to the command unchanged. `shopt -s nullglob` makes it expand to nothing instead, which is what you want in scripts.

Extended patterns, enabled with `shopt -s extglob`:

| Pattern | Matches |
|---|---|
| `?(a\|b)` | Zero or one of the alternatives |
| `*(a\|b)` | Zero or more |
| `+(a\|b)` | One or more |
| `@(a\|b)` | Exactly one |
| `!(a\|b)` | Anything except these |

```bash
shopt -s extglob
ls *.@(jpg|png|gif)     # any of three extensions
ls !(*.log)             # everything except .log files
```

### Brace expansion

Braces generate text. The names do not have to exist.

```bash
echo {a,b,c}              # → a b c
echo file{1..5}.txt       # → file1.txt file2.txt file3.txt file4.txt file5.txt
echo {01..10}             # → 01 02 03 04 05 06 07 08 09 10
echo {a..e}               # → a b c d e
echo {0..20..5}           # → 0 5 10 15 20
echo {2024..2026}-{Q1,Q2} # → 2024-Q1 2024-Q2 2025-Q1 2025-Q2 2026-Q1 2026-Q2

cp config.yml{,.bak}      # same as: cp config.yml config.yml.bak
mv photo.{jpeg,jpg}       # same as: mv photo.jpeg photo.jpg
mkdir -p app/{src,tests,docs}/{v1,v2}
```

### Quoting

| Form | Effect |
|---|---|
| `'single'` | Everything is literal. Nothing is expanded. |
| `"double"` | `$variables`, `$(commands)` and `\` escapes work; spaces and wildcards are protected |
| `\x` | Makes the one following character literal |
| `$'ansi'` | Understands escapes such as `\n` and `\t` |

```bash
name="World"
echo 'Hello $name'        # → Hello $name
echo "Hello $name"        # → Hello World
echo "Cost: \$5"          # → Cost: $5
echo "Today is $(date +%A)"
echo $'one\ttwo\nthree'   # a tab, then a line break
echo "*"                  # → *    (unquoted, * would list files)
```

Why quoting matters: an unquoted variable is split on spaces and then treated as a wildcard pattern.

```bash
file="my report.txt"
touch "$file"
rm $file                  # WRONG: tries to delete "my" and "report.txt"
rm "$file"                # right: one argument
```

**Rule of thumb: put double quotes around every `$variable` and `$(command)` unless you have a specific reason not to.**

## 9. Finding files and commands

### `find`

`find` walks a directory tree and tests every entry: `find WHERE TESTS ACTIONS`.

```bash
# By name
find . -name "*.log"                       # case-sensitive
find /etc -iname "*.CONF"                  # case-insensitive
find . -maxdepth 1 -name "*.md"            # this directory only

# By type
find . -type f                             # files
find . -type d                             # directories
find . -type l                             # symbolic links

# By size
find . -type f -size +100M                 # larger than 100 MB
find . -type f -size -10k                  # smaller than 10 KB
find . -type f -empty                      # empty files

# By time
find . -type f -mtime -7                   # modified in the last 7 days
find . -type f -mtime +30                  # modified more than 30 days ago
find . -type f -mmin -30                   # modified in the last 30 minutes
find . -newer reference.txt                # newer than another file

# By owner and permissions
find /home -user alice
find . -type f -perm 644                   # exactly 644
find / -type f -perm -4000 2>/dev/null     # setuid programs

# Combining tests
find . -type f -name "*.jpg" -size +1M                 # AND is implied
find . -type f \( -name "*.jpg" -o -name "*.png" \)    # OR
find . -type f ! -name "*.md"                          # NOT
```

Acting on the results:

```bash
find . -name "*.sh" -exec chmod +x {} +              # run one command with many files
find . -name "*.txt" -exec grep -l "TODO" {} +       # which .txt files contain TODO
find . -name "*.png" -exec cp {} /backup/ \;         # run the command once per file
find /tmp -type f -mtime +30 -delete                 # delete matches (test with -print first!)
find . -type f -printf '%s\t%p\n' | sort -nr | head  # the ten largest files
find . -type f -print0 | xargs -0 wc -l              # safe hand-off, even with odd file names
```

`{}` stands for the found path. Ending with `+` passes as many paths as possible to one command; ending with `\;` runs the command once for each path.

Skipping a directory uses the `-prune` idiom:

```bash
find . -type d -name node_modules -prune -o -type f -name "*.js" -print
```

### `locate`

`locate` searches a prebuilt index, so it is instant but only as fresh as the index.

```bash
locate nginx.conf
locate -i readme          # case-insensitive
sudo updatedb             # rebuild the index now
```

### Where is that command?

```bash
which python3             # → /usr/bin/python3
whereis ls                # binary, source and man page locations
type ll                   # → ll is aliased to `ls -alF'
command -v git            # prints the path, or nothing if not installed (best for scripts)
```

---

# Part III — Streams and text

## 10. Redirection and pipes

Every program starts with three open streams:

| Stream | Number | Default | Purpose |
|---|---|---|---|
| stdin | 0 | Keyboard | Input |
| stdout | 1 | Terminal | Normal output |
| stderr | 2 | Terminal | Error messages |

Redirection reconnects those streams to files or to other programs.

| Syntax | Effect |
|---|---|
| `cmd > file` | stdout to a file, **overwriting** it |
| `cmd >> file` | stdout **appended** to a file |
| `cmd 2> file` | stderr to a file |
| `cmd > out.txt 2> err.txt` | stdout and stderr to separate files |
| `cmd > file 2>&1` | Both to the same file |
| `cmd &> file` | Bash shorthand for the line above |
| `cmd &>> file` | Both, appended |
| `cmd < file` | Read stdin from a file |
| `cmd <<< "text"` | Feed a string to stdin (here-string) |
| `cmd << EOF` | Feed the following lines to stdin (see [section 37](#37-here-documents)) |
| `a \| b` | stdout of `a` becomes stdin of `b` |
| `a \|& b` | stdout and stderr of `a` go to `b` |

```bash
ls -l > listing.txt                  # save output (replaces the file)
date >> log.txt                      # add a line to the end
find / -name "*.conf" 2> /dev/null   # hide "Permission denied" errors
make > build.log 2>&1                # capture everything
make &> build.log                    # the same, shorter
sort < names.txt                     # read input from a file
wc -w <<< "how many words is this"   # → 5
> empty.txt                          # create or truncate a file
```

`/dev/null` is a file that discards whatever is written to it.

Order matters when combining. Redirections are processed left to right:

```bash
cmd > file 2>&1     # right: stdout goes to file, then stderr follows stdout
cmd 2>&1 > file     # wrong: stderr is pointed at the terminal, then only stdout moves
```

To avoid overwriting files by accident:

```bash
set -o noclobber
echo hi > existing.txt     # → bash: existing.txt: cannot overwrite existing file
echo hi >| existing.txt    # override for this one command
```

### Pipes

A pipe chains small tools into a bigger one. Each stage reads the previous stage's output.

```bash
ls -l /etc | less                              # page through long output
history | grep ssh                             # search your command history
ps aux | sort -k4 -nr | head -n 5              # five processes using the most memory
cut -d: -f7 /etc/passwd | sort | uniq -c       # how many users have each login shell
du -sh */ | sort -h                            # subdirectories ordered by size
dmesg | tail -n 20                             # last 20 kernel messages
```

### `tee`: save and pass along

`tee` writes its input to a file *and* to stdout.

```bash
make 2>&1 | tee build.log                # watch the build and keep a log
ls | tee files.txt | wc -l               # save the list, print the count
echo "new line" | tee -a notes.txt       # -a appends
```

A classic trap: `sudo echo "x" > /etc/protected` fails because *your* shell, not `sudo`, opens the file. Let `tee` do the writing instead:

```bash
echo "setting = 1" | sudo tee -a /etc/myapp.conf > /dev/null
```

### `xargs`: turn input into arguments

Some commands take arguments but do not read stdin (`rm`, `cp`, `mkdir`). `xargs` bridges the gap.

```bash
echo "one two three" | xargs mkdir                   # mkdir one two three
echo "a b c" | xargs -n 1 echo                       # one argument per run
find . -name "*.bak" -print0 | xargs -0 rm -f        # null-separated: safe for any file name
printf '%s\n' *.txt | xargs -I{} cp {} {}.orig       # {} is replaced by each input line
xargs -n 1 -P 4 curl -sO < urls.txt                  # four downloads in parallel
```

### Command and process substitution

```bash
echo "There are $(ls | wc -l) entries here"    # $(...) inserts a command's output
kernel=$(uname -r)                             # ...or stores it in a variable

diff <(ls dir1) <(ls dir2)                     # <(...) makes a command's output look like a file
comm -12 <(sort a.txt) <(sort b.txt)           # lines the two files have in common
```

### Grouping commands

```bash
(cd /tmp && ls)                                # ( ) runs in a subshell: your directory is unchanged
{ echo "Report"; date; df -h; } > report.txt   # { } groups commands to share one redirection
```

## 11. Searching with grep

`grep PATTERN FILE...` prints the lines that match.

```bash
grep "error" app.log                 # lines containing "error"
grep -i "error" app.log              # ignore case
grep -n "TODO" notes.txt             # show line numbers
grep -c "GET" access.log             # count matching lines
grep -v "^#" app.conf                # invert: lines that do NOT match
grep -w "is" notes.txt               # whole word only ("is", not "this")
grep -x "done" status.txt            # the whole line must match
grep -o "[0-9]\+" notes.txt          # print only the matched text, one match per line
grep -q "ready" status.txt && echo "found"    # quiet: just set the exit status
```

Searching many files:

```bash
grep "main" *.c                      # several files; matches are prefixed with the file name
grep -l "main" *.c                   # only the names of files that match
grep -L "license" *.c                # only the names of files that do NOT match
grep -rn "db_host" /etc/myapp/       # recursive, with line numbers
grep -rn --include="*.py" "import os" .       # recursive, only .py files
grep -rn --exclude-dir=.git "FIXME" .         # recursive, skipping a directory
```

Context around a match:

```bash
grep -A 3 "Exception" app.log        # 3 lines After
grep -B 2 "Exception" app.log        # 2 lines Before
grep -C 2 "Exception" app.log        # 2 lines of Context on both sides
```

Pattern flavors:

```bash
grep -E "error|warn|fatal" app.log   # extended regex: alternation without backslashes
grep -F "a.b*c" notes.txt            # fixed string: no character is special
grep -P "\d{3}-\d{4}" contacts.txt   # Perl-compatible regex (GNU grep)
grep -e "foo" -e "bar" notes.txt     # several patterns
grep -f patterns.txt notes.txt       # patterns read from a file
```

Common combinations:

```bash
grep -v -e '^#' -e '^$' app.conf             # a config file without comments or blank lines
ps aux | grep "[n]ginx"                      # find a process without matching the grep itself
grep -oE "[0-9]{1,3}(\.[0-9]{1,3}){3}" access.log | sort | uniq -c | sort -nr | head
                                             # most frequent IP addresses in a log
```

## 12. Regular expressions

A regular expression (regex) describes a pattern of text. `grep`, `sed`, `awk` and Bash's `[[ =~ ]]` all use them. Do not confuse them with file wildcards: in a wildcard `*` means "anything", in a regex it means "repeat the previous item".

| Regex | Matches |
|---|---|
| `.` | Any single character |
| `^` | Start of line |
| `$` | End of line |
| `*` | Previous item zero or more times |
| `+` | Previous item one or more times |
| `?` | Previous item zero or one time |
| `{n}`, `{n,}`, `{n,m}` | Previous item exactly n, at least n, between n and m times |
| `[abc]`, `[a-z]` | One character from the set |
| `[^abc]` | One character not in the set |
| `a\|b` | `a` or `b` |
| `( )` | Group, and capture for back-references `\1`, `\2` |
| `\.` | A literal dot (backslash removes special meaning) |
| `\b` | Word boundary (GNU) |
| `[[:digit:]]`, `[[:alpha:]]`, `[[:alnum:]]` | Digit, letter, letter or digit |
| `[[:space:]]`, `[[:upper:]]`, `[[:lower:]]`, `[[:punct:]]` | Whitespace, uppercase, lowercase, punctuation |

**Basic vs extended.** Plain `grep` and `sed` use *basic* regex, where `+ ? | ( ) { }` are literal unless backslashed. `grep -E`, `sed -E` and `awk` use *extended* regex, where they work as in the table. Use `-E` and save yourself the backslashes. Shorthands such as `\d` only exist in Perl-style regex (`grep -P`).

```bash
grep -E '^[A-Z]' notes.txt                         # lines starting with a capital letter
grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' notes.txt     # dates like 2026-11-24
grep -E '\.(jpg|png)$' files.txt                   # lines ending in .jpg or .png
grep -c '^$' notes.txt                             # number of blank lines
grep -E '^[[:space:]]*#' app.conf                  # comment lines, even indented ones
grep -E '\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b' contacts.txt   # email-like text
grep -E '^(.)(.).?\2\1$' words.txt                 # 4–5 letter palindromes, using back-references
```

## 13. Editing streams with sed

`sed` applies editing commands to each line and prints the result. The original file is untouched unless you pass `-i`.

### Substitution

The workhorse is `s/pattern/replacement/flags`.

```bash
echo "hello world" | sed 's/world/there/'        # → hello there
sed 's/cat/dog/' pets.txt                        # first match on each line
sed 's/cat/dog/g' pets.txt                       # every match (g = global)
sed 's/cat/dog/2' pets.txt                       # only the second match on each line
sed 's/cat/dog/gI' pets.txt                      # global and case-insensitive (GNU)
sed 's|/usr/local|/opt|g' paths.txt              # any delimiter works; handy for paths
sed -E 's/[0-9]+/<&>/g' notes.txt                # & is the matched text: 42 becomes <42>
echo "2026-11-24" | sed -E 's/([0-9]+)-([0-9]+)-([0-9]+)/\3\/\2\/\1/'    # → 24/11/2026
```

### Editing files in place

```bash
sed -i 's/localhost/127.0.0.1/g' app.conf        # change the file itself
sed -i.bak 's/localhost/127.0.0.1/g' app.conf    # same, keeping the original as app.conf.bak
```

### Addresses: choosing which lines

```bash
sed -n '5p' notes.txt                # print only line 5 (-n turns off automatic printing)
sed -n '5,10p' notes.txt             # lines 5 to 10
sed -n '$p' notes.txt                # the last line
sed -n '/START/,/END/p' notes.txt    # from a line matching START to one matching END
sed '3d' notes.txt                   # delete line 3
sed '1,5d' notes.txt                 # delete lines 1 to 5
sed '/^$/d' notes.txt                # delete blank lines
sed '/^#/d' app.conf                 # delete comment lines
sed '2,4s/a/b/g' notes.txt           # substitute only on lines 2 to 4
sed '/debug/s/true/false/' app.conf  # substitute only on lines containing "debug"
```

### Inserting and more

```bash
sed '1i # Generated file' app.conf           # insert a line before line 1 (GNU)
sed '$a # End of file' app.conf              # append a line after the last line (GNU)
sed 's/[[:space:]]*$//' notes.txt            # strip trailing whitespace
sed 's/^/    /' notes.txt                    # indent every line by four spaces
sed -e 's/a/b/' -e 's/c/d/' notes.txt        # several commands
sed -n '/error/I{p;q}' app.log               # print the first line containing "error", then quit
```

## 14. Processing columns with awk

`awk` splits each line into fields (`$1`, `$2`, ...) and runs `pattern { action }` rules against it. With no pattern, the action runs on every line; with no action, matching lines are printed.

The examples use this file:

```bash
cat > sales.csv <<'EOF'
region,product,units,price
north,widget,120,2.50
south,gadget,75,10.00
north,gadget,40,10.00
east,widget,200,2.50
south,widget,95,2.50
EOF
```

```bash
awk -F, '{print $2}' sales.csv                    # second column (-F sets the separator)
awk -F, '{print $1, $3}' sales.csv                # two columns, separated by a space
awk -F, 'NR > 1' sales.csv                        # skip the header (NR = line number)
awk -F, 'NR > 1 && $3 > 100' sales.csv            # rows where units > 100
# → north,widget,120,2.50
# → east,widget,200,2.50
awk -F, '$2 == "gadget" {print $1}' sales.csv     # regions that sold gadgets
awk -F, '/widget/ {n++} END {print n}' sales.csv  # count lines matching a regex   # → 3
awk -F, 'NR > 1 {sum += $3} END {print sum}' sales.csv                 # total units    # → 530
awk -F, 'NR > 1 {sum += $3} END {print sum / (NR - 1)}' sales.csv      # average units  # → 106
```

Grouping with an associative array, here revenue per region:

```bash
awk -F, 'NR > 1 {rev[$1] += $3 * $4}
         END {for (r in rev) printf "%-6s %8.2f\n", r, rev[r]}' sales.csv | sort
# → east     500.00
# → north    700.00
# → south    987.50
```

Built-in variables:

| Variable | Meaning |
|---|---|
| `$0` | The whole line |
| `$1` ... `$NF` | Fields; `$NF` is the last one |
| `NF` | Number of fields on this line |
| `NR` | Number of the current line |
| `FS` / `OFS` | Input / output field separator |
| `RS` / `ORS` | Input / output record separator |
| `FILENAME` | Name of the file being read |

More everyday uses:

```bash
awk '{print $NF}' notes.txt                        # last word of each line
awk -F: '{print $1, $7}' /etc/passwd               # user names and their shells
awk -F: '$3 >= 1000 {print $1}' /etc/passwd        # regular (non-system) users
awk 'length($0) > 80' script.sh                    # lines longer than 80 characters
awk 'NR % 2 == 0' notes.txt                        # even-numbered lines
awk 'NR >= 10 && NR <= 20' notes.txt               # lines 10 to 20
awk '!seen[$0]++' notes.txt                        # remove duplicate lines, keeping order
awk 'BEGIN {FS=","; OFS="\t"} {print $2, $1}' sales.csv   # swap columns, output tab-separated
awk -v min=100 -F, 'NR > 1 && $3 >= min' sales.csv        # pass a shell value in with -v
df -h | awk 'NR > 1 {print $5, $6}'                # use% and mount point from df
ps aux | awk '{mem[$1] += $4} END {for (u in mem) print u, mem[u] "%"}'   # memory by user
```

`BEGIN { }` runs before any input is read and `END { }` after the last line.

## 15. More text tools

### `cut`: pick columns

```bash
cut -d, -f1,3 sales.csv          # fields 1 and 3, comma-delimited
cut -d: -f1 /etc/passwd          # user names
cut -d' ' -f2- notes.txt         # field 2 to the end
cut -c1-10 notes.txt             # characters 1 to 10
```

### `sort`

```bash
sort names.txt                   # alphabetical
sort -r names.txt                # reversed
sort -n numbers.txt              # numeric (otherwise 10 sorts before 9)
sort -h sizes.txt                # human sizes: 2K < 1M < 3G
sort -u names.txt                # sorted with duplicates removed
sort -V versions.txt             # version numbers: 1.9 before 1.10
sort -t, -k3,3nr sales.csv       # by the third comma-separated field, numeric, descending
sort -k2,2 -k1,1n table.txt      # by column 2, ties broken by column 1 numerically
```

### `uniq`

`uniq` only collapses *adjacent* duplicates, so sort first.

```bash
sort names.txt | uniq            # unique lines
sort names.txt | uniq -c         # with a count in front of each
sort names.txt | uniq -d         # only lines that are duplicated
sort names.txt | uniq -u         # only lines that are not

cut -d, -f2 sales.csv | tail -n +2 | sort | uniq -c
# →       2 gadget
# →       3 widget
```

### `tr`: translate or delete characters

`tr` reads only from stdin.

```bash
echo "hello" | tr 'a-z' 'A-Z'            # → HELLO
tr -d '\r' < windows.txt > unix.txt      # remove carriage returns
tr -s ' ' < notes.txt                    # squeeze repeated spaces into one
tr ' ' '\n' < notes.txt                  # one word per line
tr -cd '[:alnum:]\n' < notes.txt         # keep only letters, digits and newlines
echo "$PATH" | tr ':' '\n'               # PATH, one directory per line
```

### `paste`, `column`, `join`

```bash
paste names.txt emails.txt       # glue files side by side, tab-separated
paste -sd, names.txt             # join all lines into one, comma-separated
column -t -s, sales.csv          # align a CSV as a neat table
join -t, a.csv b.csv             # database-style join on the first field (inputs must be sorted)
```

### Comparing

```bash
diff old.txt new.txt             # line differences
diff -u old.txt new.txt          # unified format, the one used in patches
diff -r dir1 dir2                # compare directory trees
diff -rq dir1 dir2               # only say which files differ
diff -u old.txt new.txt > fix.patch
patch old.txt < fix.patch        # apply the patch
cmp a.bin b.bin                  # byte-by-byte comparison of any two files
comm a.txt b.txt                 # three columns: only in a, only in b, in both (sorted inputs)
comm -23 <(sort a.txt) <(sort b.txt)     # lines only in a
```

### Odds and ends

```bash
rev <<< "hello"                  # → olleh
shuf names.txt                   # random order
shuf -n 1 names.txt              # one random line
seq 1 5                          # numbers 1 to 5, one per line
seq 0 10 100                     # start, step, end
fold -w 72 long.txt              # wrap lines at 72 characters
split -l 1000 big.csv chunk_     # split into 1000-line pieces: chunk_aa, chunk_ab, ...
yes | head -n 3                  # "y" three times; yes repeats forever
```

### JSON with `jq`

`jq` is not installed by default, but it is the standard tool for JSON.

```bash
echo '{"name":"alice","langs":["bash","python"]}' | jq '.name'          # → "alice"
echo '{"name":"alice","langs":["bash","python"]}' | jq -r '.langs[]'    # → bash, then python
jq '.users[] | select(.active) | .email' data.json                       # filter array elements
curl -s https://api.github.com/repos/torvalds/linux | jq '.stargazers_count'
```

### Putting it together

Word frequency in a text file:

```bash
tr -cs '[:alpha:]' '\n' < book.txt |   # one word per line
  tr 'A-Z' 'a-z' |                     # lowercase
  sort | uniq -c |                     # count each word
  sort -nr | head -n 10                # ten most common
```

Top three rows of `sales.csv` by units, formatted:

```bash
tail -n +2 sales.csv | sort -t, -k3,3nr | head -n 3 | column -t -s,
# → east   widget  200  2.50
# → north  widget  120  2.50
# → south  widget  95   2.50
```

---

# Part IV — Managing the system

## 16. Users, groups and sudo

### Who am I?

```bash
whoami              # → alice
id                  # → uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo)
groups              # groups you belong to
who                 # who is logged in
w                   # who is logged in and what they are running
last -n 5           # the five most recent logins
```

### Running commands as root

Linux separates ordinary users from **root**, the administrator account that can do anything. `sudo` runs one command with root's privileges after asking for *your* password.

```bash
sudo apt update             # one command as root
sudo -u postgres psql       # one command as another user
sudo -i                     # an interactive root shell (leave with exit)
sudo !!                     # repeat the previous command with sudo in front
sudo -l                     # list what you are allowed to run
sudo visudo                 # edit the sudo rules safely (checks syntax before saving)
su - bob                    # become bob with a full login (asks for bob's password)
```

### Managing accounts

```bash
sudo useradd -m -s /bin/bash bob     # create a user with a home directory and Bash as shell
sudo passwd bob                      # set bob's password
passwd                               # change your own
sudo usermod -aG docker bob          # add bob to a group (-a is essential, or other groups are dropped)
sudo gpasswd -d bob docker           # remove bob from a group
sudo passwd -l bob                   # lock the account
sudo userdel -r bob                  # delete the user and their home directory
sudo groupadd developers             # create a group
getent passwd bob                    # look up the account record
```

Group changes take effect at the user's next login. On Debian and Ubuntu, `adduser bob` is a friendlier interactive wrapper around `useradd`.

The account databases are plain text:

| File | Contents |
|---|---|
| `/etc/passwd` | One line per user: `name:x:UID:GID:comment:home:shell` |
| `/etc/shadow` | Password hashes (readable by root only) |
| `/etc/group` | Groups and their members |
| `/etc/sudoers` | Who may use `sudo` |

## 17. Permissions and ownership

Every file has an **owner**, a **group**, and three sets of permissions: for the owner (`u`), the group (`g`) and everyone else (`o`).

```text
-rwxr-x---  1  alice  developers  ...  deploy.sh
 │  │  │
 │  │  └─ others:  ---  no access
 │  └──── group:   r-x  read and execute
 └─────── owner:   rwx  read, write and execute
```

| Permission | On a file | On a directory |
|---|---|---|
| `r` (read) | View the contents | List the entries |
| `w` (write) | Change the contents | Create, delete and rename entries |
| `x` (execute) | Run it as a program | Enter it (`cd`) and reach what is inside |

### Numeric (octal) notation

Each permission has a value: `r` = 4, `w` = 2, `x` = 1. Add them up for each of owner, group and others.

| Mode | Symbolic | Typical use |
|---|---|---|
| `644` | `rw-r--r--` | Ordinary files |
| `600` | `rw-------` | Private files (SSH keys, credentials) |
| `755` | `rwxr-xr-x` | Programs, scripts, directories |
| `700` | `rwx------` | Private directories |
| `775` | `rwxrwxr-x` | Directories shared with a group |
| `777` | `rwxrwxrwx` | Everyone can do everything; almost never the right answer |

### `chmod`: change permissions

```bash
chmod 644 notes.txt              # numeric
chmod 755 deploy.sh
chmod 600 ~/.ssh/id_ed25519

chmod u+x deploy.sh              # symbolic: add execute for the owner
chmod +x deploy.sh               # add execute for everyone
chmod go-w notes.txt             # remove write from group and others
chmod o= secret.txt              # others get nothing
chmod u=rw,go=r notes.txt        # set exactly
chmod -R g+w shared/             # recursive
chmod -R u=rwX,go=rX public/     # capital X: execute only on directories (and files already executable)
```

### `chown` and `chgrp`: change ownership

```bash
sudo chown bob notes.txt                       # new owner
sudo chown bob:developers notes.txt            # new owner and group
sudo chown -R www-data:www-data /var/www/site  # recursive
sudo chgrp developers notes.txt                # group only
```

### Default permissions: `umask`

New files start from `666` and new directories from `777`; the umask is then removed from that.

```bash
umask               # → 0022
                    # files:       666 without 022 = 644
                    # directories: 777 without 022 = 755
umask 027           # for this session: files 640, directories 750
```

### Special bits

```bash
chmod u+s program       # setuid: runs with the file owner's privileges (e.g. /usr/bin/passwd)
chmod g+s shared/       # setgid on a directory: new files inherit the directory's group
chmod +t /srv/dropbox   # sticky bit: only a file's owner can delete it (this is how /tmp works)
chmod 2775 shared/      # numeric form: a leading 4 = setuid, 2 = setgid, 1 = sticky
ls -ld /tmp             # → drwxrwxrwt ...   the trailing t is the sticky bit
```

### Access control lists

When owner, group and others are not enough, ACLs grant rights to specific users or groups.

```bash
setfacl -m u:bob:rw report.txt       # give bob read and write on one file
setfacl -m g:auditors:r report.txt   # give a group read access
getfacl report.txt                   # show the ACL
setfacl -x u:bob report.txt          # remove bob's entry
```

## 18. Processes and jobs

A **process** is a running program. Each has a process ID (PID), a parent (PPID) and an owner.

### Looking at processes

```bash
ps                          # processes in this terminal
ps aux                      # every process, BSD style
ps -ef                      # every process, with parent PIDs
ps -u alice                 # one user's processes
ps -p 1234 -o pid,etime,cmd # chosen columns for one PID
ps -eo pid,ppid,user,%cpu,%mem,cmd --sort=-%cpu | head    # biggest CPU users
ps -ef --forest             # show the parent/child tree
pstree -p                   # the tree, more compactly
pgrep nginx                 # PIDs whose name matches
pgrep -a nginx              # PIDs with full command lines
pgrep -u alice -f "python server.py"    # match the whole command line, one user only
```

`top` shows a live view (`q` quits, `P` sorts by CPU, `M` by memory, `k` kills, `1` shows each CPU). `htop` is a more comfortable alternative if installed.

### Signals and killing

You don't "kill" a process directly: you send it a **signal**, and it reacts.

| Signal | Number | Meaning | Keyboard |
|---|---|---|---|
| `SIGHUP` | 1 | Terminal closed; many daemons reload their configuration | |
| `SIGINT` | 2 | Interrupt | `Ctrl+C` |
| `SIGQUIT` | 3 | Quit and dump core | `Ctrl+\` |
| `SIGKILL` | 9 | Die immediately; cannot be caught or ignored | |
| `SIGTERM` | 15 | Please terminate (the default) | |
| `SIGCONT` | 18 | Resume after a stop | |
| `SIGSTOP` | 19 | Pause; cannot be caught | |
| `SIGTSTP` | 20 | Pause from the terminal | `Ctrl+Z` |

```bash
kill 1234                   # send SIGTERM: ask politely
kill -9 1234                # send SIGKILL: last resort, no cleanup possible
kill -HUP 1234              # by name
kill -l                     # list all signals
pkill firefox               # by process name
pkill -f "python server.py" # by full command line
killall nginx               # every process with exactly this name
```

Try `SIGTERM` first and give the program a few seconds. `SIGKILL` gives it no chance to save data or remove temporary files.

### Job control

Jobs are the processes started from your current shell.

```bash
sleep 300 &                 # start in the background      # → [1] 4242
jobs                        # list jobs                    # → [1]+  Running   sleep 300 &
fg %1                       # bring job 1 to the foreground
                            # ...press Ctrl+Z to suspend it
bg %1                       # let it continue in the background
kill %1                     # signal a job by its number
wait                        # block until all background jobs finish
```

Keeping work alive after you log out:

```bash
nohup ./long-task.sh > task.log 2>&1 &     # immune to hangup; output goes to task.log
disown -h %1                               # protect a job that is already running
```

For anything longer than a quick task, use `tmux` ([section 44](#44-terminal-multiplexing-with-tmux)).

### Priorities, limits and repetition

```bash
nice -n 10 ./heavy-job.sh           # start with lower priority (19 = lowest, -20 = highest)
sudo renice -n -5 -p 1234           # change a running process (raising priority needs root)
timeout 30s curl -s example.com     # give up after 30 seconds (exit status 124)
time ./script.sh                    # how long did it take?
watch -n 2 df -h                    # rerun a command every 2 seconds, full screen
watch -d 'ls -l /var/spool/queue'   # highlight what changed between runs
```

### What is using this file or port?

```bash
sudo lsof -i :8080          # which process has port 8080 open
lsof -p 1234                # files opened by a process
lsof +D /mnt/usb            # what keeps a directory busy
```

## 19. System and disk information

### The system

```bash
uname -a                # kernel name, version and architecture
uname -r                # just the kernel release
cat /etc/os-release     # distribution name and version
hostnamectl             # host name, OS, kernel, hardware summary
uptime                  # how long the machine has been up, and the load averages
nproc                   # number of CPU cores
lscpu                   # CPU details
free -h                 # memory and swap usage
lsusb ; lspci           # USB and PCI devices
sudo dmesg | tail       # recent kernel messages
vmstat 2 5              # memory/CPU/IO statistics, every 2 seconds, 5 times
```

Much of this comes from the virtual files in `/proc`:

```bash
cat /proc/cpuinfo       # one block per CPU core
cat /proc/meminfo       # detailed memory counters
cat /proc/loadavg       # load averages
cat /proc/1234/cmdline | tr '\0' ' '    # the command line of process 1234
```

### Disks

```bash
df -h                       # free space on every mounted filesystem
df -hT                      # ...with the filesystem type
df -h /home                 # the filesystem that holds one path
du -sh ~/Downloads          # total size of a directory
du -sh *                    # size of each item here
du -h --max-depth=1 /var | sort -h      # subdirectories of /var, smallest to largest
du -ah . | sort -rh | head -n 20        # the 20 biggest files and directories below here
lsblk                       # disks and partitions as a tree
lsblk -f                    # ...with filesystems, labels and UUIDs
```

Mounting:

```bash
sudo mount /dev/sdb1 /mnt/usb      # attach a filesystem to a directory
sudo umount /mnt/usb               # detach it (note the spelling: umount)
mount | column -t                  # everything currently mounted
findmnt /home                      # details of one mount point
```

Filesystems that should be mounted at every boot are listed in `/etc/fstab`.

### Date and time

```bash
date                               # → Tue Nov 24 22:39:00 CET 2026
date +%F                           # → 2026-11-24
date "+%Y-%m-%d %H:%M:%S"          # → 2026-11-24 22:39:00
date +%s                           # seconds since 1970-01-01 UTC
date -u                            # in UTC
date -d "next friday"              # GNU date understands descriptions
date -d "2 days ago" +%F
date -d @1700000000                # convert an epoch timestamp
cal                                # this month's calendar
timedatectl                        # time zone and clock synchronisation status
```

## 20. Archives and compression

`tar` bundles many files into one archive; a compressor such as `gzip` then shrinks it. `tar` can do both steps at once.

| Flag | Meaning |
|---|---|
| `-c` | Create an archive |
| `-x` | Extract |
| `-t` | List the contents |
| `-f FILE` | The archive file (almost always needed) |
| `-v` | Verbose: print names as they are processed |
| `-z` / `-j` / `-J` | Compress with gzip / bzip2 / xz |
| `-C DIR` | Change to DIR first |

```bash
tar -czf project.tar.gz project/                 # create, gzip-compressed
tar -cJf project.tar.xz project/                 # create, xz-compressed (smaller, slower)
tar -tzf project.tar.gz                          # list without extracting
tar -xzf project.tar.gz                          # extract here
tar -xzf project.tar.gz -C /tmp/restore          # extract somewhere else
tar -xf anything.tar.xz                          # on extract, the compression is detected for you
tar -xzf project.tar.gz project/README.md        # extract a single file
tar -czf site.tar.gz --exclude='node_modules' --exclude='*.log' site/
tar -czf "docs-$(date +%F).tar.gz" ~/Documents   # a dated backup
```

Compressing single files:

```bash
gzip big.log                # → big.log.gz (the original is replaced)
gzip -k big.log             # keep the original
gunzip big.log.gz           # decompress
zcat big.log.gz | head      # read without decompressing to disk
zgrep "error" big.log.gz    # grep inside a .gz file
xz -k big.log ; unxz big.log.xz
zstd big.log ; zstd -d big.log.zst
```

| Tool | Extension | Speed | Compression |
|---|---|---|---|
| gzip | `.gz` | Fast | Good; the universal default |
| bzip2 | `.bz2` | Slow | Better than gzip; mostly superseded |
| xz | `.xz` | Slowest to compress | Best |
| zstd | `.zst` | Very fast | Close to xz at high levels |

Zip files, for exchanging with Windows and macOS:

```bash
zip -r site.zip site/           # create
unzip site.zip                  # extract here
unzip site.zip -d /tmp/site     # extract into a directory
unzip -l site.zip               # list the contents
```

## 21. Networking

### Interfaces, addresses and routes

```bash
ip addr                     # all interfaces and their addresses (short: ip a)
ip -br addr                 # brief, one line per interface
ip route                    # routing table; the "default" line is your gateway
ip link set eth0 up         # bring an interface up (root)
hostname -I                 # this machine's IP addresses
cat /etc/resolv.conf        # the DNS servers in use
```

### Testing connectivity

```bash
ping -c 4 example.com           # four echo requests, then stop
traceroute example.com          # the hops along the way (or: tracepath)
nc -zv example.com 443          # is TCP port 443 reachable?
```

### DNS

```bash
dig example.com                 # full DNS answer
dig +short example.com          # just the address
dig MX example.com +short       # mail servers
dig -x 93.184.216.34            # reverse lookup
host example.com                # a simpler lookup tool
```

### Ports and connections

```bash
ss -tulpn                       # listening TCP and UDP ports with their processes (use sudo to see all)
ss -tn state established        # active TCP connections
sudo ss -tlnp | grep ':80 '     # what is listening on port 80
```

### `curl`: talk to URLs

```bash
curl https://example.com                       # print the response body
curl -I https://example.com                    # headers only
curl -L https://example.com/short              # follow redirects
curl -o page.html https://example.com          # save under a name you choose
curl -O https://example.com/files/data.zip     # save under the remote name
curl -fsSL https://example.com/install.sh -o install.sh    # quiet, fail on HTTP errors, follow redirects
curl -s https://api.github.com/users/torvalds | jq '.name' # query a JSON API

curl -X POST https://api.example.com/items \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer $TOKEN" \
     -d '{"name": "widget", "qty": 3}'         # send JSON

curl -u alice https://example.com/private      # basic auth; prompts for the password
curl -F "file=@report.pdf" https://example.com/upload      # upload a file as a form
curl -w '%{http_code}\n' -s -o /dev/null https://example.com   # print only the status code
```

### `wget`: download files

```bash
wget https://example.com/big.iso               # download
wget -c https://example.com/big.iso            # resume a partial download
wget -O latest.tar.gz https://example.com/dl   # choose the file name
wget -q -P ~/Downloads https://example.com/a.zip   # quietly, into a directory
wget -i urls.txt                               # every URL in a file
```

### Firewalls

Which front end you have depends on the distribution.

```bash
sudo ufw status                    # Ubuntu and Debian
sudo ufw allow 22/tcp
sudo ufw enable

sudo firewall-cmd --list-all       # Fedora and RHEL
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
```

## 22. Remote access: ssh, scp, rsync

### `ssh`

```bash
ssh alice@server.example.com               # log in
ssh -p 2222 alice@server.example.com       # non-standard port
ssh alice@server 'df -h /'                 # run one command and return
ssh alice@server 'bash -s' < local.sh      # run a local script on the remote machine
```

Key-based login is both safer and more convenient than passwords:

```bash
ssh-keygen -t ed25519 -C "alice@laptop"    # create a key pair (set a passphrase)
ssh-copy-id alice@server                   # install the public key on the server
ssh alice@server                           # no account password needed from now on
```

The private key (`~/.ssh/id_ed25519`) never leaves your machine. Only the `.pub` file is shared.

Give servers short names in `~/.ssh/config`:

```text
Host web
    HostName server.example.com
    User alice
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

After that, `ssh web`, `scp file web:` and `rsync ... web:...` all work.

Tunnels:

```bash
ssh -L 8080:localhost:80 alice@server      # your localhost:8080 reaches port 80 on the server
ssh -R 9000:localhost:3000 alice@server    # the server's port 9000 reaches your localhost:3000
ssh -D 1080 -N alice@server                # a SOCKS proxy on localhost:1080
```

### `scp`: copy over SSH

```bash
scp report.pdf alice@server:/home/alice/      # upload
scp alice@server:/var/log/app.log .           # download
scp -r site/ alice@server:/var/www/           # a directory
scp -P 2222 report.pdf alice@server:          # port (capital P here, lowercase for ssh)
```

### `rsync`: efficient synchronisation

`rsync` transfers only what changed, which makes it ideal for backups and deployments.

```bash
rsync -avh src/ dest/                              # local copy: archive mode, verbose, readable sizes
rsync -avhn src/ dest/                             # -n: dry run, show what would happen
rsync -avz site/ alice@server:/var/www/site/       # to a remote machine, compressed in transit
rsync -avz alice@server:/var/www/site/ site/       # from a remote machine
rsync -av --delete src/ dest/                      # mirror: also delete what is gone from src
rsync -av --exclude '.git' --exclude '*.tmp' src/ dest/
rsync -avP big.iso alice@server:                   # show progress and keep partial files for resuming
```

The trailing slash on the source matters:

- `rsync -a src/ dest/` copies the **contents** of `src` into `dest`.
- `rsync -a src dest/` copies the **directory itself**, giving `dest/src`.

Always try `--delete` with `-n` first.

## 23. Package management

Software is installed from repositories with the distribution's package manager.

| Task | Debian, Ubuntu | Fedora, RHEL | Arch | openSUSE |
|---|---|---|---|---|
| Refresh the package list | `sudo apt update` | automatic | `sudo pacman -Sy` | `sudo zypper refresh` |
| Upgrade everything | `sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` | `sudo zypper update` |
| Install | `sudo apt install pkg` | `sudo dnf install pkg` | `sudo pacman -S pkg` | `sudo zypper install pkg` |
| Remove | `sudo apt remove pkg` | `sudo dnf remove pkg` | `sudo pacman -Rs pkg` | `sudo zypper remove pkg` |
| Search | `apt search word` | `dnf search word` | `pacman -Ss word` | `zypper search word` |
| Show details | `apt show pkg` | `dnf info pkg` | `pacman -Si pkg` | `zypper info pkg` |
| List installed | `apt list --installed` | `dnf list --installed` | `pacman -Q` | `zypper search -i` |
| Files in a package | `dpkg -L pkg` | `rpm -ql pkg` | `pacman -Ql pkg` | `rpm -ql pkg` |
| Which package owns a file | `dpkg -S /path` | `rpm -qf /path` | `pacman -Qo /path` | `rpm -qf /path` |
| Install a local file | `sudo apt install ./pkg.deb` | `sudo dnf install ./pkg.rpm` | `sudo pacman -U pkg.tar.zst` | `sudo zypper install ./pkg.rpm` |

On Arch, always upgrade with `-Syu` rather than refreshing alone with `-Sy`.

```bash
sudo apt update && sudo apt upgrade -y     # the usual Debian/Ubuntu update
sudo apt install git curl htop             # several packages at once
sudo apt autoremove                        # remove dependencies nothing needs any more
apt list --upgradable                      # what would be upgraded
```

Distribution-independent formats also exist: `snap install <pkg>` and `flatpak install <pkg>`.

## 24. Services and logs

Most distributions use **systemd** to start and supervise background services ("units").

```bash
systemctl status nginx                 # is it running? recent log lines?
sudo systemctl start nginx             # start now
sudo systemctl stop nginx              # stop now
sudo systemctl restart nginx           # stop, then start
sudo systemctl reload nginx            # reread configuration without stopping
sudo systemctl enable nginx            # start at every boot
sudo systemctl enable --now nginx      # enable and start in one step
sudo systemctl disable nginx           # don't start at boot
systemctl is-active nginx              # → active
systemctl is-enabled nginx             # → enabled
systemctl list-units --type=service --state=running    # everything that is running
systemctl --failed                     # units that failed
sudo systemctl daemon-reload           # after editing a unit file
```

### Logs with `journalctl`

```bash
journalctl -u nginx                    # everything logged by one service
journalctl -u nginx -f                 # follow live
journalctl -u nginx -n 50              # the last 50 lines
journalctl -u nginx --since "1 hour ago"
journalctl --since "2026-11-24 08:00" --until "2026-11-24 09:00"
journalctl -p err -b                   # errors and worse since this boot
journalctl -k                          # kernel messages
journalctl --disk-usage                # how much space the journal takes
```

Traditional text logs live in `/var/log` (`syslog` or `messages`, `auth.log`, and per-application directories).

### Power

```bash
sudo reboot
sudo poweroff
sudo shutdown -h now                   # halt now
sudo shutdown -r +10 "Rebooting for updates"    # reboot in 10 minutes, warning logged-in users
sudo shutdown -c                       # cancel a pending shutdown
```

## 25. Scheduling tasks

### `cron`: repeat on a schedule

```bash
crontab -e          # edit your schedule
crontab -l          # show it
crontab -r          # delete ALL of it, without asking — careful, r sits next to e
```

Each line is five time fields followed by a command:

```text
┌───────── minute        (0–59)
│ ┌─────── hour          (0–23)
│ │ ┌───── day of month  (1–31)
│ │ │ ┌─── month         (1–12)
│ │ │ │ ┌─ day of week   (0–7; both 0 and 7 mean Sunday)
│ │ │ │ │
* * * * *  command to run
```

`*` means "every", `*/5` "every fifth", `1-5` a range and `1,15` a list.

```text
0 2 * * *      /home/alice/bin/backup.sh >> /home/alice/backup.log 2>&1   # every day at 02:00
*/5 * * * *    /usr/local/bin/healthcheck.sh                              # every five minutes
30 8 * * 1-5   /home/alice/bin/report.sh                                  # weekdays at 08:30
0 0 1 * *      /home/alice/bin/monthly.sh                                 # first day of each month
0 */6 * * *    /home/alice/bin/sync.sh                                    # every six hours
@reboot        /home/alice/bin/on-startup.sh                              # once, at boot
@daily         /home/alice/bin/cleanup.sh                                 # same as 0 0 * * *
```

Cron jobs run with a minimal environment, so:

- Use absolute paths for scripts and files.
- Redirect output to a log file (as in the first example) or it will be mailed or lost.
- Set anything you rely on, such as `PATH`, at the top of the crontab.

### `at`: run once, later

```bash
echo "tar -czf /tmp/docs.tar.gz ~/Documents" | at 23:00
echo "notify-send 'Tea is ready'" | at now + 4 minutes
atq                 # list pending jobs
atrm 3              # remove job number 3
```

systemd **timers** are the modern alternative to cron; `systemctl list-timers` shows the ones your system already uses.

## 26. Environment and shell configuration

### Variables in the environment

A **shell variable** exists only in the current shell. An **environment variable** has been exported, so every program you start receives a copy.

```bash
printenv                    # all environment variables
printenv HOME               # one of them
echo "$PATH"                # the same idea, via the shell
export EDITOR=vim           # create or export a variable
unset EDITOR                # remove it
env LANG=C sort names.txt   # set a variable for one command only
LANG=C sort names.txt       # shorter form of the same
```

| Variable | Meaning |
|---|---|
| `HOME` | Your home directory |
| `USER` | Your user name |
| `PWD` / `OLDPWD` | Current / previous directory |
| `PATH` | Directories searched for commands, separated by `:` |
| `SHELL` | Your login shell |
| `EDITOR` | Preferred text editor |
| `LANG` | Language and character encoding |
| `PS1` | The prompt |
| `HISTSIZE` | Number of commands remembered in memory |
| `RANDOM` | A new random number (0–32767) each time it is read |
| `SECONDS` | Seconds since the shell started |

### `PATH`

When you type `git`, Bash searches each directory in `PATH`, in order, for an executable with that name.

```bash
echo "$PATH" | tr ':' '\n'              # one directory per line
export PATH="$HOME/.local/bin:$PATH"    # add a directory at the front
```

### Startup files

| File | Read by |
|---|---|
| `/etc/profile`, then the first of `~/.bash_profile`, `~/.bash_login`, `~/.profile` | **Login** shells (SSH sessions, console logins) |
| `~/.bashrc` | **Interactive non-login** shells (a new terminal window or tab) |
| `~/.bash_logout` | Login shells, on exit |

Most setups have the profile file load `~/.bashrc`, so in practice you put your settings in `~/.bashrc`. Changes apply to new shells; to apply them now run `source ~/.bashrc`.

### Aliases

```bash
alias ll='ls -alFh'                     # define
alias gs='git status'
alias ..='cd ..'
alias rm='rm -i'                        # make rm ask first
alias                                   # list all aliases
unalias gs                              # remove one
\rm notes.txt                           # a leading backslash bypasses an alias once
```

Aliases typed at the prompt vanish when the shell closes. Put them in `~/.bashrc` to keep them.

### A starter `~/.bashrc`

```bash
# --- history ---
HISTSIZE=10000                  # commands kept in memory
HISTFILESIZE=20000              # commands kept in ~/.bash_history
HISTCONTROL=ignoreboth          # skip duplicates and lines starting with a space
HISTTIMEFORMAT='%F %T  '        # show timestamps in `history`
shopt -s histappend             # append to the history file instead of overwriting it

# --- behaviour ---
shopt -s globstar               # enable **
shopt -s cdspell                # fix small typos in cd
shopt -s checkwinsize           # keep LINES and COLUMNS correct after resizing

# --- environment ---
export EDITOR=vim
export PATH="$HOME/.local/bin:$HOME/bin:$PATH"

# --- aliases ---
alias ll='ls -alFh'
alias grep='grep --color=auto'
alias df='df -h'

# --- functions ---
mkcd() { mkdir -p "$1" && cd "$1"; }      # make a directory and enter it

extract() {                               # unpack almost anything
  case "$1" in
    *.tar.gz|*.tgz)   tar -xzf "$1" ;;
    *.tar.bz2|*.tbz2) tar -xjf "$1" ;;
    *.tar.xz)         tar -xJf "$1" ;;
    *.tar)            tar -xf  "$1" ;;
    *.zip)            unzip "$1" ;;
    *.gz)             gunzip "$1" ;;
    *)                echo "extract: don't know how to unpack '$1'" >&2; return 1 ;;
  esac
}

# --- prompt: green user@host, blue directory ---
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '
```

Prompt escapes: `\u` user, `\h` host, `\w` full directory, `\W` last directory component, `\t` time, `\$` shows `$` or `#`, `\n` newline. Colour codes must be wrapped in `\[ ... \]` so Bash can measure the prompt's width correctly.

### Shell options

```bash
shopt                   # list Bash options and their state
shopt -s nullglob       # switch one on
shopt -u nullglob       # switch it off
set -o                  # list the older POSIX-style options
set -o vi               # vi-style command-line editing (set -o emacs to go back)
```

---

# Part V — Bash scripting

A script is a text file of commands. Anything you can type at the prompt can go in a script, and every construct in this part also works at the prompt.

## 27. Your first script

Create `hello.sh`:

```bash
#!/usr/bin/env bash
# hello.sh: greet the current user

echo "Hello, $(whoami)!"
echo "Today is $(date +%A), and you are in $PWD."
```

The first line is the **shebang**. It tells the kernel which interpreter runs the file. `#!/usr/bin/env bash` finds Bash through `PATH`; `#!/bin/bash` names it directly. Both are common.

```bash
chmod +x hello.sh       # make it executable (once)
./hello.sh              # run it; "./" is required because the current directory is not in PATH
bash hello.sh           # run it without the execute bit
source hello.sh         # run it inside the current shell (short form: . hello.sh)
```

The difference matters: `./hello.sh` runs in a new process, so any variables it sets or `cd` it performs disappear when it ends. `source` runs the lines in *your* shell, so they stick. That is why you `source ~/.bashrc`.

To call a script from anywhere, put it in a directory that is in your `PATH`, such as `~/.local/bin` or `~/bin`.

## 28. Variables

```bash
name="Alice"                 # assign: NO spaces around =
age=30
greeting="Hello, $name"      # variables expand inside double quotes
echo "$greeting"             # → Hello, Alice
echo "${name}'s files"       # braces mark where the name ends   # → Alice's files
today=$(date +%F)            # store a command's output
count=$(ls | wc -l)
readonly max_retries=5       # cannot be changed afterwards
unset age                    # remove a variable
```

The most common beginner error:

```bash
name = "Alice"     # WRONG: runs a command called "name" with arguments "=" and "Alice"
name="Alice"       # right
```

Variable names may contain letters, digits and underscores and cannot start with a digit. By convention, use `lowercase` for your own variables and leave `UPPERCASE` to environment variables such as `PATH` and `HOME`, so you never overwrite one by accident.

### Shell variables vs exported variables

```bash
colour=blue
bash -c 'echo "child sees: $colour"'     # → child sees:
export colour
bash -c 'echo "child sees: $colour"'     # → child sees: blue
```

### `declare`: variables with attributes

```bash
declare -i total=5       # integer: total+=3 gives 8 rather than "53"
declare -r version=2     # read-only
declare -l lower="HeLLo" # stored in lowercase   # → hello
declare -u upper="HeLLo" # stored in uppercase   # → HELLO
declare -x api_url="https://example.com"         # exported
declare -a list          # indexed array      (section 36)
declare -A map           # associative array  (section 36)
declare -p total         # show how a variable is defined   # → declare -i total="5"
```

## 29. Special parameters and arguments

| Parameter | Meaning |
|---|---|
| `$0` | Name of the script |
| `$1` ... `$9`, `${10}` | Positional arguments |
| `$#` | Number of arguments |
| `"$@"` | All arguments, each as a separate word (use this one) |
| `"$*"` | All arguments joined into a single word |
| `$?` | Exit status of the last command |
| `$$` | PID of the current shell |
| `$!` | PID of the most recent background job |
| `$_` | Last argument of the previous command |

Save as `args.sh`:

```bash
#!/usr/bin/env bash
echo "Script name : $0"
echo "First arg   : $1"
echo "Arg count   : $#"
for arg in "$@"; do
  echo "  -> $arg"
done
```

```bash
./args.sh one "two words" three
# → Script name : ./args.sh
# → First arg   : one
# → Arg count   : 3
# →   -> one
# →   -> two words
# →   -> three
```

Had the loop used an unquoted `$@` or `$*`, "two words" would have been split into two arguments. Always write `"$@"`.

`shift` discards `$1` and moves everything down one place:

```bash
#!/usr/bin/env bash
command="$1"       # first argument
shift              # drop it; "$@" now holds the rest
echo "Command: $command, remaining: $*"
```

Guarding against missing arguments:

```bash
if (( $# < 2 )); then
  echo "Usage: $0 <source> <destination>" >&2
  exit 1
fi
```

## 30. Expansions

Before running a line, Bash rewrites it in a fixed order:

1. Brace expansion: `{a,b}`
2. Tilde expansion: `~`
3. Parameter, arithmetic and command substitution: `$var`, `$(( ))`, `$( )`
4. Word splitting (of unquoted results)
5. Pathname expansion (wildcards)
6. Quote removal

### Parameter expansion

`${ }` can do far more than fetch a value.

| Syntax | Result |
|---|---|
| `${var:-default}` | `default` if `var` is unset or empty |
| `${var:=default}` | Same, and also assigns it to `var` |
| `${var:?message}` | Abort with `message` if `var` is unset or empty |
| `${var:+value}` | `value` if `var` is set and non-empty, otherwise nothing |
| `${#var}` | Length of the value |
| `${var:offset:length}` | Substring |
| `${var#pattern}` / `${var##pattern}` | Remove the shortest / longest match from the **start** |
| `${var%pattern}` / `${var%%pattern}` | Remove the shortest / longest match from the **end** |
| `${var/old/new}` / `${var//old/new}` | Replace the first / every match |
| `${var/#old/new}` / `${var/%old/new}` | Replace only at the start / end |
| `${var^}` / `${var^^}` | Uppercase the first / every letter |
| `${var,}` / `${var,,}` | Lowercase the first / every letter |
| `${!name}` | Indirection: the value of the variable whose name is in `name` |

A memory aid: on a keyboard `#` is left of `$` (start of the string) and `%` is right of it (end).

```bash
file="/home/alice/docs/report.final.tar.gz"

echo "${file##*/}"          # → report.final.tar.gz        (like basename)
echo "${file%/*}"           # → /home/alice/docs           (like dirname)
echo "${file##*.}"          # → gz                         (extension)
echo "${file%.*}"           # → /home/alice/docs/report.final.tar
echo "${file%%.*}"          # → /home/alice/docs/report
echo "${file#*.}"           # → final.tar.gz
echo "${file/alice/bob}"    # → /home/bob/docs/report.final.tar.gz
echo "${file//\//_}"        # → _home_alice_docs_report.final.tar.gz
echo "${#file}"             # → 36
echo "${file:0:5}"          # → /home
echo "${file:6:5}"          # → alice
echo "${file: -6}"          # → tar.gz     (note the space before the minus)
```

```bash
name="alice smith"
echo "${name^}"             # → Alice smith
echo "${name^^}"            # → ALICE SMITH
shout="LOUD"
echo "${shout,,}"           # → loud
```

Defaults and required values:

```bash
echo "Editor: ${EDITOR:-nano}"            # fall back to nano if EDITOR is not set
: "${LOG_DIR:=/var/log/myapp}"            # set LOG_DIR unless it already has a value
src="${1:?Usage: $0 <source>}"            # stop with a message if no argument was given
echo "Verbose${DEBUG:+ (debug on)}"       # extra text only when DEBUG is set
```

Renaming with expansions:

```bash
for f in *.jpeg; do
  mv -- "$f" "${f%.jpeg}.jpg"             # photo.jpeg → photo.jpg
done
```

### Command substitution

```bash
now=$(date +%H:%M)
echo "It is $now"
lines=$(wc -l < notes.txt)
kernel_major=$(uname -r | cut -d. -f1)
newest=$(ls -t | head -n 1)
echo "Parent directory: $(basename "$(dirname "$PWD")")"    # nests cleanly
```

The older backtick form `` `date` `` does the same but is hard to nest and to read. Prefer `$( )`.

### Word splitting

After an *unquoted* expansion, Bash splits the result on the characters in `IFS` (space, tab and newline by default). That is occasionally useful and frequently a bug.

```bash
list="a b c"
for x in $list;   do echo "[$x]"; done    # → [a] [b] [c]   three words
for x in "$list"; do echo "[$x]"; done    # → [a b c]       one word
```

## 31. Arithmetic

Bash does **integer** arithmetic inside `$(( ))` (produces a value) and `(( ))` (a command). Variables need no `$` inside.

```bash
echo $(( 7 + 3 ))          # → 10
echo $(( 7 / 2 ))          # → 3      integer division
echo $(( 7 % 2 ))          # → 1      remainder
echo $(( 2 ** 10 ))        # → 1024   power
echo $(( (1 + 2) * 3 ))    # → 9

x=5
(( x++ ))                  # increment
(( x *= 2 ))               # compound assignment
echo "$x"                  # → 12

a=17 b=5
echo "$a / $b = $(( a / b )) remainder $(( a % b ))"    # → 17 / 5 = 3 remainder 2

echo $(( 16#ff ))          # → 255    hexadecimal
echo $(( 2#1010 ))         # → 10     binary
echo $(( RANDOM % 6 + 1 )) # a dice roll
```

Operators: `+ - * / % **`, comparisons `< <= > >= == !=`, logic `&& || !`, bitwise `& | ^ ~ << >>`, and the ternary `cond ? a : b`.

A number with a leading zero is read as octal, so `$(( 08 ))` is an error. Force base 10 with `$(( 10#08 ))`.

For decimals, hand the work to `bc` or `awk`:

```bash
echo "scale=2; 7 / 2" | bc                    # → 3.50
echo "scale=4; sqrt(2)" | bc                  # → 1.4142
awk 'BEGIN {printf "%.2f\n", 7 / 2}'          # → 3.50
```

## 32. Input and output

### `echo` and `printf`

```bash
echo "Hello"                 # print with a trailing newline
echo -n "No newline"         # suppress the newline
echo -e "Tab\there"          # interpret backslash escapes
```

`printf` is more predictable and gives full control over formatting. It does not add a newline for you.

```bash
printf 'Hello, %s!\n' "Alice"                   # → Hello, Alice!
printf '%s is %d years old\n' "Bob" 42          # → Bob is 42 years old
printf '%5.2f\n' 3.14159                        # →  3.14
printf '%05d\n' 42                              # → 00042
printf '%-10s|%5s|\n' "left" "right"            # → left      |right|
printf '%x\n' 255                               # → ff
printf '%s\n' one two three                     # the format repeats for extra arguments
printf -v padded '%03d' 7                       # store in a variable instead of printing
echo "$padded"                                  # → 007
```

| Specifier | Meaning |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating point (`%.2f` = two decimals) |
| `%x` / `%o` | Hexadecimal / octal |
| `%q` | Quoted so that the shell can read it back |
| `%%` | A literal percent sign |

### Reading input

```bash
read -r name                           # read one line into a variable
read -rp "Your name: " name            # with a prompt
read -rsp "Password: " password; echo  # silent input (then print the missing newline)
read -rp "Continue? [y/N] " -n 1 reply; echo     # a single keypress
read -rt 5 -p "Quick, answer: " answer || echo "Too slow"    # time out after 5 seconds
read -r first rest <<< "one two three" # split words: first=one, rest="two three"
IFS=, read -r a b c <<< "1,2,3"        # split on commas
read -ra words <<< "split into array"  # into an array
```

Always pass `-r`; without it, `read` mangles backslashes.

A confirmation prompt:

```bash
read -rp "Delete all logs? [y/N] " answer
if [[ "$answer" =~ ^[Yy]$ ]]; then
  echo "Deleting..."
else
  echo "Cancelled."
fi
```

### Writing errors to stderr

```bash
echo "Something went wrong" >&2
```

## 33. Conditionals

### `if`

`if` runs a command and looks at its **exit status**: 0 means true, anything else means false.

```bash
if grep -q "alice" /etc/passwd; then
  echo "alice has an account"
fi
```

```bash
read -rp "Enter a number: " n
if (( n < 0 )); then
  echo "negative"
elif (( n == 0 )); then
  echo "zero"
else
  echo "positive"
fi
```

### Test commands

| Form | Use for |
|---|---|
| `[[ ... ]]` | Strings and files. The modern Bash form: use it by default. |
| `(( ... ))` | Integer arithmetic and comparisons |
| `[ ... ]` | The older POSIX form; needed only in scripts that must run under plain `sh` |

`[[ ]]` is safer than `[ ]`: variables are not word-split inside it, `&&` and `||` work, and it supports patterns and regular expressions.

**File tests**

| Test | True if |
|---|---|
| `-e path` | It exists |
| `-f path` | It is a regular file |
| `-d path` | It is a directory |
| `-L path` | It is a symbolic link |
| `-s path` | It exists and is not empty |
| `-r path`, `-w path`, `-x path` | You can read, write, execute it |
| `a -nt b`, `a -ot b` | `a` is newer than, older than `b` |

**String tests**

| Test | True if |
|---|---|
| `-z "$s"` | The string is empty |
| `-n "$s"` | The string is not empty |
| `"$a" == "$b"` | They are equal |
| `"$a" != "$b"` | They differ |
| `"$a" < "$b"` | `a` sorts before `b` |
| `"$s" == pattern*` | It matches a wildcard pattern (right side unquoted) |
| `"$s" =~ regex` | It matches an extended regular expression |

**Integer tests**: `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` inside `[[ ]]`, or the far more readable `(( a < b ))`.

**Combining**: `[[ A && B ]]`, `[[ A || B ]]`, `[[ ! A ]]`.

```bash
if [[ -f "$file" ]]; then echo "file exists"; fi
if [[ ! -d "$dir" ]]; then mkdir -p "$dir"; fi
if [[ -z "$name" ]]; then echo "name is empty"; fi
if [[ "$USER" == "root" ]]; then echo "running as root"; fi
if [[ "$file" == *.txt ]]; then echo "a text file"; fi
if [[ -r "$file" && -s "$file" ]]; then echo "readable and not empty"; fi
if (( count > 10 && count < 100 )); then echo "two digits"; fi
if ! command -v git > /dev/null; then echo "git is not installed" >&2; fi
```

Regular expressions capture into the `BASH_REMATCH` array:

```bash
date="2026-11-24"
if [[ "$date" =~ ^([0-9]{4})-([0-9]{2})-([0-9]{2})$ ]]; then
  echo "year=${BASH_REMATCH[1]} month=${BASH_REMATCH[2]} day=${BASH_REMATCH[3]}"
fi
# → year=2026 month=11 day=24
```

### Short-circuit one-liners

```bash
[[ -d logs ]] || mkdir logs                        # create only if missing
[[ -f .env ]] && source .env                       # load only if present
cd "$dir" || exit 1                                # stop if cd fails
command -v jq > /dev/null || { echo "jq is required" >&2; exit 1; }
```

Avoid `a && b || c` as a substitute for if/else: `c` also runs when `b` fails.

### `case`

`case` matches one value against wildcard patterns. It is the cleanest way to handle many alternatives.

```bash
case "$1" in
  start)
    echo "Starting" ;;
  stop)
    echo "Stopping" ;;
  restart|reload)
    echo "Restarting" ;;
  *)
    echo "Usage: $0 {start|stop|restart}" >&2
    exit 1 ;;
esac
```

```bash
case "$filename" in
  *.jpg|*.jpeg|*.png) echo "image" ;;
  *.mp4|*.mkv)        echo "video" ;;
  [0-9]*)             echo "starts with a digit" ;;
  ?)                  echo "a single character" ;;
  *)                  echo "something else" ;;
esac
```

## 34. Loops

### `for`

```bash
for fruit in apple banana cherry; do
  echo "I like $fruit"
done

for i in {1..5}; do echo "Round $i"; done           # a range

for i in {0..20..5}; do echo "$i"; done             # with a step: 0 5 10 15 20

for (( i = 0; i < 5; i++ )); do                     # C style
  echo "index $i"
done

for f in *.txt; do                                  # files matching a pattern
  [[ -e "$f" ]] || continue                         # nothing matched: skip
  echo "$f has $(wc -l < "$f") lines"
done

for arg in "$@"; do echo "argument: $arg"; done     # the script's arguments

for host in web1 web2 db1; do                       # the same command on several machines
  ssh "$host" uptime
done

for n in $(seq 1 3); do echo "$n"; done             # output of a command (fine for simple words)
```

### `while` and `until`

```bash
count=1
while (( count <= 5 )); do
  echo "count is $count"
  (( count++ ))
done

until ping -c 1 -W 1 example.com &> /dev/null; do   # repeat UNTIL the command succeeds
  echo "waiting for network..."
  sleep 5
done

while true; do                                       # forever; stop with Ctrl+C or break
  date
  sleep 60
done
```

### Reading a file line by line

```bash
while IFS= read -r line; do
  echo "Line: $line"
done < notes.txt
```

`IFS=` preserves leading and trailing spaces, and `-r` preserves backslashes. To split each line into fields, set `IFS` for the `read`:

```bash
while IFS=, read -r region product units price; do
  echo "$region sold $units x $product"
done < <(tail -n +2 sales.csv)
# → north sold 120 x widget
# → south sold 75 x gadget
# → ...
```

### `break` and `continue`

```bash
for i in {1..10}; do
  (( i == 3 )) && continue      # skip 3
  (( i == 6 )) && break         # stop completely at 6
  echo "$i"
done
# → 1 2 4 5
```

### The pipe-into-loop trap

Each part of a pipeline runs in a subshell, so variables changed inside `cmd | while ...` are lost:

```bash
total=0
printf '1\n2\n3\n' | while read -r n; do (( total += n )); done
echo "$total"       # → 0   the loop's total lived in a subshell

total=0
while read -r n; do (( total += n )); done < <(printf '1\n2\n3\n')
echo "$total"       # → 6   process substitution keeps the loop in this shell
```

### Running things in parallel

```bash
for f in *.log; do
  gzip "$f" &       # start each job in the background
done
wait                # pause here until every job has finished
echo "all compressed"
```

### `select`: a quick menu

```bash
select choice in "Show date" "Show disk usage" "Quit"; do
  case "$choice" in
    "Show date")       date ;;
    "Show disk usage") df -h / ;;
    "Quit")            break ;;
    *)                 echo "Pick 1, 2 or 3" ;;
  esac
done
```

## 35. Functions

```bash
greet() {
  local name="${1:-World}"      # local: visible only inside the function
  echo "Hello, $name!"
}

greet               # → Hello, World!
greet Alice         # → Hello, Alice!
```

Inside a function, `$1`, `$2`, `$#` and `"$@"` refer to the *function's* arguments. A function must be defined before the line that calls it.

### Returning results

A function has two channels:

- Its **exit status** (0–255), set with `return`, for success or failure.
- Its **output**, captured with `$( )`, for data.

```bash
is_even() {
  (( $1 % 2 == 0 ))             # the status of the last command becomes the function's status
}
if is_even 4; then echo "4 is even"; fi

to_upper() {
  echo "${1^^}"
}
result=$(to_upper "hello")
echo "$result"                  # → HELLO

file_size() {
  [[ -f "$1" ]] || return 1     # fail early
  stat -c %s "$1"
}
size=$(file_size /etc/hostname) && echo "size: $size bytes"
```

### Scope

Variables are **global** unless declared `local`. Declare every variable inside a function as `local`.

```bash
counter=0
bump() {
  local step=${1:-1}
  (( counter += step ))         # changes the global on purpose
}
bump; bump 5
echo "$counter"                 # → 6
echo "${step:-unset}"           # → unset
```

A function can fill a variable chosen by its caller through a name reference:

```bash
fill() {
  local -n out=$1               # "out" is now another name for the caller's variable
  out=(one two three)
}
fill result
echo "${result[1]}"             # → two
```

### Useful small functions

```bash
log()  { printf '%s  %s\n' "$(date '+%F %T')" "$*"; }
warn() { echo "WARNING: $*" >&2; }
die()  { echo "ERROR: $*" >&2; exit 1; }

require() {                      # check that programs are installed
  local cmd
  for cmd in "$@"; do
    command -v "$cmd" > /dev/null || die "'$cmd' is required but not installed"
  done
}

log "Backup started"
require tar gzip rsync
[[ -d /data ]] || die "/data does not exist"
```

Keep shared functions in one file and load it from several scripts with `source /path/to/lib.sh`.

## 36. Arrays

### Indexed arrays

```bash
fruits=("apple" "banana" "cherry")

echo "${fruits[0]}"             # → apple            (indexes start at 0)
echo "${fruits[-1]}"            # → cherry           (last element)
echo "${fruits[@]}"             # → apple banana cherry
echo "${#fruits[@]}"            # → 3                (number of elements)
echo "${!fruits[@]}"            # → 0 1 2            (the indexes)

fruits+=("date")                # append
fruits[1]="blueberry"           # replace
echo "${fruits[@]:1:2}"         # → blueberry cherry (slice: start 1, length 2)
unset 'fruits[0]'               # remove an element (leaves a gap in the indexes)

for f in "${fruits[@]}"; do
  echo "fruit: $f"
done

for i in "${!fruits[@]}"; do
  echo "$i = ${fruits[i]}"
done
```

Always quote `"${array[@]}"`: it expands to one word per element, even when elements contain spaces.

Filling arrays:

```bash
files=(*.txt)                                   # from a wildcard
mapfile -t lines < notes.txt                    # one element per line of a file
mapfile -t users < <(cut -d: -f1 /etc/passwd)   # from a command
IFS=, read -ra parts <<< "a,b,c"                # by splitting a string
args=("$@")                                     # a copy of the script's arguments
```

Joining and sorting:

```bash
letters=(c a b)
joined=$(IFS=,; echo "${letters[*]}")           # → c,a,b
mapfile -t sorted < <(printf '%s\n' "${letters[@]}" | sort)
echo "${sorted[@]}"                             # → a b c
```

Arrays are also the right way to build a command piece by piece:

```bash
cmd=(rsync -av --delete)
[[ -n "${DRY_RUN:-}" ]] && cmd+=(--dry-run)
cmd+=("$src/" "$dest/")
"${cmd[@]}"                                     # runs it with every argument intact
```

### Associative arrays

Key–value maps. They must be declared with `declare -A`.

```bash
declare -A capital=(
  [France]="Paris"
  [Italy]="Rome"
  [Japan]="Tokyo"
)

echo "${capital[Italy]}"            # → Rome
capital[Spain]="Madrid"             # add or replace
echo "${#capital[@]}"               # → 4
echo "${!capital[@]}"               # the keys (in no particular order)

for country in "${!capital[@]}"; do
  echo "$country: ${capital[$country]}"
done

if [[ -v capital[Peru] ]]; then echo "known"; else echo "unknown"; fi    # → unknown
unset 'capital[Japan]'              # remove a key
```

Counting things is the classic use:

```bash
declare -A count
while read -r word; do
  (( count[$word]++ ))
done < <(tr -cs '[:alpha:]' '\n' < notes.txt)

for word in "${!count[@]}"; do
  echo "${count[$word]} $word"
done | sort -rn | head -n 5
```

## 37. Here-documents

A here-document feeds a block of lines to a command's stdin. The word after `<<` (conventionally `EOF`) marks where the block ends.

```bash
cat <<EOF
Hello $USER,
your home directory is $HOME
and today is $(date +%A).
EOF
```

Quote the marker to switch off all expansion:

```bash
cat <<'EOF'
$HOME and $(date) are printed literally here.
EOF
```

Writing a file from a script:

```bash
cat > app.conf <<EOF
# generated on $(date +%F)
user = $USER
port = 8080
EOF
```

`<<-` strips leading **tab** characters, so the block can be indented with tabs inside functions and loops. The same mechanism feeds other programs:

```bash
ssh alice@server 'bash -s' <<'EOF'
cd /var/www/site
git pull
sudo systemctl reload nginx
EOF

psql mydb <<SQL
SELECT count(*) FROM users;
SQL
```

A common use is a help text:

```bash
usage() {
  cat <<EOF
Usage: $(basename "$0") [options] <file>

Options:
  -v          verbose output
  -o <file>   write the result to <file>
  -h          show this help
EOF
}
```

## 38. Exit codes and error handling

Every command returns a number from 0 to 255 when it finishes. **0 means success**; anything else is a failure.

```bash
ls /etc > /dev/null;  echo $?      # → 0
ls /nonexistent 2> /dev/null; echo $?    # → 2
```

| Code | Usual meaning |
|---|---|
| 0 | Success |
| 1 | General error |
| 2 | Wrong usage of a command |
| 126 | Found but not executable |
| 127 | Command not found |
| 128 + N | Killed by signal N (130 = `Ctrl+C`, 137 = `SIGKILL`, 143 = `SIGTERM`) |

End your own scripts with `exit 0` for success or `exit <n>` for a failure.

### Strict mode

By default a script carries on after a command fails. Three settings make it stop instead:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Setting | Effect |
|---|---|
| `set -e` | Exit as soon as a command fails |
| `set -u` | Treat the use of an unset variable as an error |
| `set -o pipefail` | A pipeline fails if *any* stage fails, not only the last |

`set -e` deliberately ignores failures in places where a failure is being tested: the condition of `if`, `while` and `until`, and every command but the last in an `&&` or `||` chain. To let a single command fail on purpose, write `command || true`.

In a pipeline, the status of every stage is available in `PIPESTATUS`:

```bash
false | true
echo "${PIPESTATUS[@]}"     # → 1 0
```

### Handling failures yourself

```bash
if ! cp "$src" "$dest"; then
  echo "Copy failed" >&2
  exit 1
fi

mkdir -p "$dir" || { echo "Cannot create $dir" >&2; exit 1; }

if output=$(some_command 2>&1); then
  echo "OK: $output"
else
  status=$?
  echo "Failed with status $status: $output" >&2
fi
```

### `trap`: run code when the script ends or is interrupted

```bash
#!/usr/bin/env bash
set -euo pipefail

workdir=$(mktemp -d)
cleanup() {
  rm -rf "$workdir"
}
trap cleanup EXIT                                     # runs however the script ends
trap 'echo "Interrupted" >&2; exit 130' INT TERM      # Ctrl+C or kill
trap 'echo "Error on line $LINENO" >&2' ERR           # any failing command

echo "Working in $workdir"
cp /etc/hostname "$workdir/"
# ... the directory is removed automatically, even if a command above fails
```

| Trap | Fires when |
|---|---|
| `EXIT` | The shell exits for any reason |
| `ERR` | A command fails (same rules as `set -e`) |
| `INT` | `Ctrl+C` is pressed |
| `TERM` | The process receives `SIGTERM` |
| `DEBUG` | Before every command |

## 39. Parsing options

### `getopts` for short options

```bash
#!/usr/bin/env bash
# opts.sh: demonstrate option parsing

usage() {
  echo "Usage: $0 [-v] [-n count] [-o file] <input>..." >&2
  exit 1
}

verbose=false
count=1
outfile="out.txt"

while getopts ":vn:o:h" opt; do
  case "$opt" in
    v)  verbose=true ;;
    n)  count="$OPTARG" ;;
    o)  outfile="$OPTARG" ;;
    h)  usage ;;
    :)  echo "Option -$OPTARG needs a value" >&2; usage ;;
    \?) echo "Unknown option: -$OPTARG" >&2; usage ;;
  esac
done
shift $(( OPTIND - 1 ))       # remove the parsed options; "$@" is now the remaining arguments

(( $# > 0 )) || usage

echo "verbose=$verbose count=$count outfile=$outfile"
echo "inputs: $*"
```

```bash
./opts.sh -v -n 3 -o result.txt a.txt b.txt
# → verbose=true count=3 outfile=result.txt
# → inputs: a.txt b.txt
```

In the option string `":vn:o:h"`, a letter followed by `:` takes a value (available in `$OPTARG`). The leading `:` selects silent mode, where you print your own error messages via the `:` and `\?` cases.

### A loop for long options

`getopts` does not understand `--long` options. A `while`/`case` loop does:

```bash
verbose=false
outfile=""

while (( $# > 0 )); do
  case "$1" in
    -v|--verbose)  verbose=true; shift ;;
    -o|--output)   outfile="$2"; shift 2 ;;
    --output=*)    outfile="${1#*=}"; shift ;;
    -h|--help)     usage ;;
    --)            shift; break ;;
    -*)            echo "Unknown option: $1" >&2; exit 1 ;;
    *)             break ;;
  esac
done
# "$@" now holds the positional arguments
```

## 40. Debugging

```bash
bash -n script.sh           # check the syntax without running anything
bash -x script.sh           # trace: print each command, after expansion, before running it
bash -v script.sh           # print each line as it is read
```

Tracing only part of a script:

```bash
set -x                      # tracing on
problematic_function "$arg"
set +x                      # tracing off
```

A more informative trace prefix: set `PS4` near the top of the script, before `set -x`.

```bash
PS4='+ ${BASH_SOURCE##*/}:${LINENO}: '
set -x
cp a.txt b.txt
# → + script.sh:12: cp a.txt b.txt
```

Other techniques:

```bash
echo "DEBUG: count=$count file=$file" >&2       # print state to stderr
declare -p my_array                             # show exactly what a variable holds
trap 'echo "line $LINENO: exit status $?" >&2' ERR   # report where failures happen
```

**ShellCheck** is a static analyser that catches most quoting mistakes and common bugs before you run anything. Install the `shellcheck` package and run `shellcheck script.sh`. It is the single most effective way to write better shell scripts.

## 41. Best practices and pitfalls

### A template for new scripts

```bash
#!/usr/bin/env bash
#
# name.sh: one line saying what this does
# Usage: name.sh [options] <argument>

set -euo pipefail

die() { echo "ERROR: $*" >&2; exit 1; }

main() {
  (( $# >= 1 )) || die "Usage: $0 <argument>"
  local arg="$1"

  echo "Working on $arg"
}

main "$@"
```

### Habits worth forming

1. **Quote every expansion**: `"$var"`, `"$(cmd)"`, `"${array[@]}"`.
2. Start scripts with `set -euo pipefail`.
3. Use `[[ ]]` for tests and `(( ))` for numbers.
4. Use `$( )`, not backticks.
5. Declare function variables `local`.
6. Send errors to stderr (`>&2`) and exit with a non-zero status.
7. Check that `cd` worked: `cd "$dir" || exit 1`.
8. Create temporary files with `mktemp` and remove them in a `trap ... EXIT`.
9. Loop over files with wildcards, never over the output of `ls`.
10. Run ShellCheck on everything.

### Common mistakes

| Mistake | Better | Why |
|---|---|---|
| `rm $file` | `rm -- "$file"` | Unquoted names break on spaces, wildcards and leading dashes |
| `for f in $(ls *.txt)` | `for f in *.txt` | The output of `ls` is split on spaces |
| `cat file \| grep x` | `grep x file` | The extra process adds nothing |
| ``x=`cmd` `` | `x=$(cmd)` | Readable and nestable |
| `[ $a == $b ]` | `[[ "$a" == "$b" ]]` | `[ ]` fails when a variable is empty or has spaces |
| `if [ $n > 5 ]` | `if (( n > 5 ))` | Inside `[ ]`, `>` is a redirection that creates a file named `5` |
| `cd "$dir"; rm -rf *` | `cd "$dir" && rm -rf ./*` | If `cd` fails, the `rm` runs in the wrong place |
| `rm -rf "$dir"/*` | `rm -rf "${dir:?}"/*` | If `dir` is empty this becomes `rm -rf /*` |
| `read line` | `IFS= read -r line` | Keeps whitespace and backslashes intact |
| `cmd \| while read ...` then using the variables | `while read ...; done < <(cmd)` | A piped loop runs in a subshell |
| `echo $var` | `printf '%s\n' "$var"` | `echo` misbehaves on values such as `-n` |
| `var = value` | `var=value` | Spaces turn the assignment into a command |

Two surprises that come with strict mode:

- `(( count++ ))` returns a failing status when the expression evaluates to 0, which stops a `set -e` script the first time `count` is 0. Write `count=$(( count + 1 ))` instead.
- `some_command | head -n 1` can fail under `pipefail`: `head` exits early, the writer is killed by `SIGPIPE`, and the pipeline reports status 141. Use a tool that reads all its input (for example `awk 'NR <= 1'`) or append `|| true`.

## 42. Complete example scripts

Each of these is a complete, working script that combines the techniques above.

### Backup with rotation

```bash
#!/usr/bin/env bash
# backup.sh — archive a directory and keep only the newest N archives
# Usage: backup.sh <source_dir> <dest_dir> [keep]
set -euo pipefail

src="${1:?Usage: $0 <source_dir> <dest_dir> [keep]}"
dest="${2:?Usage: $0 <source_dir> <dest_dir> [keep]}"
keep="${3:-7}"

[[ -d "$src" ]] || { echo "Source directory not found: $src" >&2; exit 1; }
mkdir -p "$dest"

name="$(basename "$src")"
stamp="$(date +%Y%m%d-%H%M%S)"
archive="$dest/$name-$stamp.tar.gz"

tar -czf "$archive" -C "$(dirname "$src")" "$name"
echo "Created $archive ($(du -h "$archive" | cut -f1))"

# The timestamp makes names sort chronologically, and a wildcard expands in sorted
# order, so the oldest archives come first in this array.
archives=("$dest/$name"-????????-??????.tar.gz)
excess=$(( ${#archives[@]} - keep ))

if (( excess > 0 )); then
  for old in "${archives[@]:0:excess}"; do
    rm -f -- "$old"
    echo "Removed old backup: $old"
  done
fi
```

```bash
./backup.sh ~/Documents /mnt/backup 5
# → Created /mnt/backup/Documents-20261124-223900.tar.gz (48M)
```

### Web server log summary

```bash
#!/usr/bin/env bash
# logstats.sh — summarise a web server access log (common or combined format)
# Usage: logstats.sh <access.log> [top_n]
set -euo pipefail

log="${1:?Usage: $0 <access.log> [top_n]}"
top="${2:-5}"

[[ -r "$log" ]] || { echo "Cannot read $log" >&2; exit 1; }

# Print the first N lines. Unlike head, awk reads all its input,
# so the pipeline cannot fail with SIGPIPE under "set -o pipefail".
first() { awk -v n="$1" 'NR <= n'; }

echo "== Total requests"
wc -l < "$log"

echo "== Top $top client addresses"
awk '{print $1}' "$log" | sort | uniq -c | sort -rn | first "$top"

echo "== Requests per status code"
awk '{count[$9]++} END {for (code in count) print code, count[code]}' "$log" | sort

echo "== Top $top requested paths"
awk '{print $7}' "$log" | sort | uniq -c | sort -rn | first "$top"

echo "== Data sent"
awk '$10 ~ /^[0-9]+$/ {sum += $10} END {printf "%.2f MB\n", sum / 1024 / 1024}' "$log"
```

### Batch rename with a dry-run mode

```bash
#!/usr/bin/env bash
# rename-ext.sh — change the extension of every matching file in the current directory
# Usage: rename-ext.sh [-n] <old_ext> <new_ext>      (-n = dry run: show, don't rename)
set -euo pipefail

dry_run=false
if [[ "${1:-}" == "-n" ]]; then
  dry_run=true
  shift
fi

old="${1:?Usage: $0 [-n] <old_ext> <new_ext>}"
new="${2:?Usage: $0 [-n] <old_ext> <new_ext>}"

shopt -s nullglob                 # no matches: the loop simply does not run
count=0

for f in *."$old"; do
  target="${f%."$old"}.$new"
  if [[ -e "$target" ]]; then
    echo "skip: $target already exists" >&2
    continue
  fi
  if $dry_run; then
    echo "would rename: $f -> $target"
  else
    mv -- "$f" "$target"
    echo "renamed: $f -> $target"
  fi
  count=$(( count + 1 ))
done

echo "$count file(s) processed"
```

```bash
./rename-ext.sh -n jpeg jpg
# → would rename: beach.jpeg -> beach.jpg
# → would rename: my cat.jpeg -> my cat.jpg
# → 2 file(s) processed
```

### System health report

```bash
#!/usr/bin/env bash
# health.sh — print a short system report; exit 1 if any disk is fuller than the threshold
# Usage: health.sh [threshold_percent]
set -uo pipefail

threshold="${1:-80}"

echo "Host:    $(hostname)"
echo "Kernel:  $(uname -r)"
echo "Uptime:  $(uptime -p)"
echo "Load:    $(cut -d' ' -f1-3 /proc/loadavg)"
echo "Memory:  $(free -h | awk '/^Mem:/ {print $3 " used of " $2}')"
echo
echo "Disk usage (warning at ${threshold}%):"

status=0
while read -r pct mount; do
  usage="${pct%\%}"                         # strip the % sign
  if (( usage >= threshold )); then
    printf '  %-8s %4s  %s\n' "WARNING" "$pct" "$mount"
    status=1
  else
    printf '  %-8s %4s  %s\n' "ok" "$pct" "$mount"
  fi
done < <(df --output=pcent,target -x tmpfs -x devtmpfs | tail -n +2)

exit "$status"
```

Run it from cron and get mail only when something is wrong:

```text
0 * * * *  /home/alice/bin/health.sh 90 > /tmp/health.txt || mail -s "Disk warning" alice@example.com < /tmp/health.txt
```

### Retry with exponential backoff

A reusable function for flaky network operations:

```bash
#!/usr/bin/env bash
# retry.sh — run a command until it succeeds, waiting longer after each failure
# Usage: retry.sh <max_attempts> <initial_delay_seconds> <command> [args...]
set -uo pipefail

retry() {
  local max="$1" delay="$2" attempt=1
  shift 2
  until "$@"; do
    if (( attempt >= max )); then
      echo "Giving up after $attempt attempts: $*" >&2
      return 1
    fi
    echo "Attempt $attempt failed; retrying in ${delay}s..." >&2
    sleep "$delay"
    attempt=$(( attempt + 1 ))
    delay=$(( delay * 2 ))
  done
}

(( $# >= 3 )) || { echo "Usage: $0 <max_attempts> <initial_delay> <command> [args...]" >&2; exit 2; }
retry "$@"
```

```bash
./retry.sh 5 1 curl -fsS -o /dev/null https://example.com/health
```

---

# Part VI — Everyday productivity

## 43. Keyboard shortcuts and history

### Editing the command line

| Key | Action |
|---|---|
| `Tab` | Complete a command, file name or option; press twice to list the choices |
| `Ctrl+A` / `Ctrl+E` | Jump to the start / end of the line |
| `Alt+B` / `Alt+F` | Move back / forward one word |
| `Ctrl+U` | Delete from the cursor to the start of the line |
| `Ctrl+K` | Delete from the cursor to the end of the line |
| `Ctrl+W` | Delete the word before the cursor |
| `Ctrl+Y` | Paste what the last delete removed |
| `Ctrl+L` | Clear the screen |
| `Ctrl+X Ctrl+E` | Edit the current command in your `$EDITOR` |
| `Alt+.` | Insert the last argument of the previous command |

### Controlling programs

| Key | Action |
|---|---|
| `Ctrl+C` | Interrupt the running program |
| `Ctrl+Z` | Suspend it (resume with `fg` or `bg`) |
| `Ctrl+D` | End of input; at an empty prompt, log out |
| `Ctrl+S` / `Ctrl+Q` | Freeze / unfreeze terminal output |

### History

```bash
history                 # numbered list of past commands
history 20              # the last 20
history | grep rsync    # search it
!!                      # run the previous command again
sudo !!                 # ...with sudo in front
!42                     # run command number 42
!-2                     # run the command before last
!ssh                    # run the most recent command starting with "ssh"
!$                      # the last argument of the previous command
!*                      # all arguments of the previous command
^old^new                # rerun the previous command with "old" replaced by "new"
history -c              # clear this session's history
```

```bash
mkdir -p ~/projects/new-site
cd !$                   # → cd ~/projects/new-site

cat /var/log/sylog      # typo
^sylog^syslog           # → cat /var/log/syslog
```

`Ctrl+R` is the fastest way to reuse a command: press it, type any fragment, press `Ctrl+R` again to step through older matches, `Enter` to run, or an arrow key to edit first.

A command typed with a leading space is not saved to history when `HISTCONTROL` contains `ignorespace` or `ignoreboth`. That is handy for the occasional command containing a secret.

## 44. Terminal multiplexing with tmux

`tmux` keeps terminal sessions alive on a machine after you disconnect and lets you split one terminal into several panes. It is the right tool for long-running jobs over SSH.

```bash
tmux new -s work            # start a session named "work"
tmux ls                     # list sessions
tmux attach -t work         # reattach
tmux kill-session -t work   # end a session
```

Inside tmux, commands start with the prefix `Ctrl+B`:

| Keys | Action |
|---|---|
| `Ctrl+B` `d` | Detach, leaving everything running |
| `Ctrl+B` `c` | New window |
| `Ctrl+B` `n` / `p` | Next / previous window |
| `Ctrl+B` `%` | Split into left and right panes |
| `Ctrl+B` `"` | Split into top and bottom panes |
| `Ctrl+B` arrow | Move between panes |
| `Ctrl+B` `[` | Scroll mode (`q` to leave) |

A typical session: `ssh server`, `tmux new -s deploy`, start the long job, `Ctrl+B d`, log out. Later: `ssh server`, `tmux attach -t deploy`.

## 45. Useful one-liners

```bash
# The 10 largest files and directories below here
du -ah . 2> /dev/null | sort -rh | head -n 10

# Count files by extension
find . -type f -name '*.*' | sed 's/.*\.//' | sort | uniq -c | sort -rn

# Find and replace across many files
grep -rl "old_name" src/ | xargs sed -i 's/old_name/new_name/g'

# Which process is listening on port 8080?
sudo ss -tlnp | grep ':8080 '

# Total number of lines in all Python files
find . -name '*.py' -print0 | xargs -0 cat | wc -l

# Replace spaces with underscores in file names
for f in *\ *; do mv -- "$f" "${f// /_}"; done

# Make a dated backup copy of a file
cp app.conf{,.$(date +%F).bak}

# Show a CSV as an aligned, scrollable table
column -t -s, data.csv | less -S

# Lines in a.txt that are not in b.txt
grep -Fxv -f b.txt a.txt

# Follow a log and show only errors
tail -F app.log | grep --line-buffered -i "error"

# Your most-used commands (if HISTTIMEFORMAT adds a date and time, print $4 instead of $2)
history | awk '{print $2}' | sort | uniq -c | sort -rn | head

# Run a command on several servers
for h in web1 web2 web3; do echo "== $h"; ssh "$h" uptime; done

# Generate a random password
openssl rand -base64 18

# Serve the current directory over HTTP on port 8000
python3 -m http.server 8000

# Keep retrying until a command succeeds
until ./flaky.sh; do sleep 2; done

# Delete files older than 30 days (check with -print before using -delete)
find /var/tmp/myapp -type f -mtime +30 -print

# Compare a local file with one on a server
diff notes.txt <(ssh server 'cat notes.txt')

# Time a block of commands
time { sleep 1; sleep 2; }

# Show the 5 processes using the most memory
ps -eo pid,user,%mem,cmd --sort=-%mem | head -n 6

# Extract a column from a CSV and sum it
cut -d, -f3 sales.csv | tail -n +2 | paste -sd+ | bc      # → 530
```

## 46. Commands that can destroy data

The shell does what you say, immediately and without a safety net. Know these before you meet them.

| Command | What happens |
|---|---|
| `rm -rf /` or `rm -rf /*` | Deletes everything it can reach. There is no undo. |
| `rm -rf "$DIR"/*` with `DIR` unset | Becomes `rm -rf /*`. Write `"${DIR:?}"` so the script stops instead. |
| `rm -rf * .git` typed in the wrong directory | Check with `pwd` and `ls` first. |
| `dd if=image.iso of=/dev/sda` | Overwrites a whole disk. Confirm the target with `lsblk`. |
| `mkfs.ext4 /dev/sdb1` | Formats a partition, erasing it. |
| `> important.txt` | Empties the file. So does `cmd file > file`: the shell truncates it before `cmd` reads it. |
| `chmod -R 777 /` or `chown -R` on system directories | Wrecks the system's permissions; usually means reinstalling. |
| `:(){ :\|:& };:` | A "fork bomb" that spawns processes until the machine freezes. |
| `curl https://... \| sudo bash` | Runs code you have not read as root. Download, read, then run. |
| `kill -9 -1` | Kills every process you are allowed to signal. |
| `crontab -r` | Deletes your whole crontab without asking. |
| `mv file1 file2` | Silently replaces `file2`. Use `mv -i` or `mv -n`. |

Defensive habits:

- Preview with `ls <pattern>` before `rm <pattern>`.
- Use the dry-run flag when a tool has one: `rsync -n`, `apt -s`, `find ... -print` before `-delete`.
- Keep `sudo` for single commands rather than working in a root shell.
- In scripts, `set -u` and `"${var:?}"` catch empty variables before they reach `rm`.
- Have backups, and test that you can restore from them.

## 47. Quick reference

### Files and directories

| Task | Command |
|---|---|
| Where am I? | `pwd` |
| List files, detailed, including hidden | `ls -lah` |
| Change directory / go back | `cd <dir>` / `cd -` |
| Create a directory tree | `mkdir -p a/b/c` |
| Copy a file / a directory | `cp a b` / `cp -r dir1 dir2` |
| Move or rename | `mv old new` |
| Delete a file / a directory | `rm file` / `rm -r dir` |
| Create a symlink | `ln -s target link` |
| Find by name | `find . -name "*.txt"` |
| Disk space / directory size | `df -h` / `du -sh dir` |

### Viewing and searching text

| Task | Command |
|---|---|
| Page through a file | `less file` |
| First / last lines | `head -n 20 file` / `tail -n 20 file` |
| Follow a growing log | `tail -f file` |
| Search in a file | `grep "text" file` |
| Search recursively | `grep -rn "text" dir/` |
| Replace text | `sed -i 's/old/new/g' file` |
| Print a column | `awk '{print $2}' file` |
| Sort and count duplicates | `sort file \| uniq -c \| sort -rn` |
| Count lines | `wc -l file` |

### Permissions and users

| Task | Command |
|---|---|
| Make a script executable | `chmod +x script.sh` |
| Set exact permissions | `chmod 644 file` |
| Change owner | `sudo chown user:group file` |
| Run as root | `sudo <command>` |
| Who am I, and in which groups | `id` |

### Processes

| Task | Command |
|---|---|
| List processes | `ps aux` |
| Live view | `top` |
| Find a process | `pgrep -a name` |
| Stop a process | `kill <pid>` |
| Run in the background | `command &` |
| List / resume jobs | `jobs` / `fg %1` |

### Network

| Task | Command |
|---|---|
| My addresses | `ip -br addr` |
| Test a host | `ping -c 4 host` |
| Listening ports | `ss -tulpn` |
| Fetch a URL | `curl -L url` |
| Download a file | `wget url` |
| Log in remotely | `ssh user@host` |
| Synchronise directories | `rsync -avh src/ dest/` |

### Archives

| Task | Command |
|---|---|
| Create `.tar.gz` | `tar -czf out.tar.gz dir/` |
| Extract | `tar -xf archive.tar.gz` |
| List contents | `tar -tf archive.tar.gz` |
| Zip / unzip | `zip -r out.zip dir/` / `unzip out.zip` |

### Scripting syntax

```bash
#!/usr/bin/env bash
set -euo pipefail

var="value"                         # assign
echo "${var:-default}"              # use, with a fallback
result=$(command)                   # capture output
n=$(( n + 1 ))                      # arithmetic

if [[ -f "$file" ]]; then ...; elif (( n > 3 )); then ...; else ...; fi

case "$x" in a|b) ... ;; *) ... ;; esac

for item in "${array[@]}"; do ...; done
for (( i = 0; i < 10; i++ )); do ...; done
while IFS= read -r line; do ...; done < file

name() { local arg="$1"; ...; return 0; }

array=(a b c); echo "${array[0]} ${#array[@]}"
declare -A map=([key]=value); echo "${map[key]}"

command > out.txt 2> err.txt        # redirect
command &> all.txt                  # both streams
a | b                               # pipe
a && b || c                         # run b if a succeeds, c if either fails
trap 'cleanup' EXIT                 # always clean up
```

## 48. Where to go next

- **`man bash`**: the complete, authoritative reference, available offline.
- **GNU Bash Reference Manual**: <https://www.gnu.org/software/bash/manual/>. The same material, organised for the web.
- **ShellCheck**: <https://www.shellcheck.net/>. Paste a script and get explanations of every problem it finds.
- **Greg's Wiki**: <https://mywiki.wooledge.org/BashGuide>. A careful tutorial; its BashFAQ and BashPitfalls pages answer most "why doesn't this work?" questions.
- **explainshell**: <https://explainshell.com/>. Paste any command line to see what each part means.
- **tldr pages**: <https://tldr.sh/>. Short, practical examples for thousands of commands.

The fastest way to learn is to use the shell for real work: automate one small task you do by hand every week, then improve the script as you learn more.
