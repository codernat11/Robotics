# **Ubuntu Linux Command Line & Git Exam — Solutions**

---

## **Section A — Basic Linux commands**

### **Q1**
```bash
pwd
```

### **Q2**
```bash
ls -la
```

### **Q3**
```bash
mkdir -p robot_ws/src/{navigation,localization} robot_ws/config robot_ws/logs
```

### **Q4**
```bash
touch main.cpp config.yaml README.md
```

### **Q5**
```bash
cp -r robot_ws backup
```

### **Q6**
```bash
mv config.yaml robot_config.yaml
```

### **Q7**
```bash
tail -n 20 system.log
```

### **Q8**
```bash
which python3
```

### **Q9**
* `cd /` : Navigate to the system's base root directory (`root directory`).
* `cd ~` : Navigate to the current user's home directory (`home directory`).
* `cd ..` : Move up one level to the parent directory (`parent directory`).
* `cd -` : Switch back to the previous directory you were in before the last `cd` command.

### **Q10**
```bash
man chmod
```
*(Or to view a quick usage summary: `chmod --help`)*

---

## **Section B — Intermediate Linux commands**

### **Q11**
```bash
find ~ -type f -name "*.cpp"
```

### **Q12**
```bash
grep -rni "ERROR" --include="*.log" .
```

### **Q13**
```bash
grep -c "WARNING" robot.log
```

### **Q14**
* `echo "Robot started" > robot.log` : Writes the text to the file and overwrites (erases) any existing content (or creates the file if it doesn't exist).
* `echo "Robot started" >> robot.log` : Appends (`append`) the text to the end of the file without deleting existing content.

### **Q15**
```bash
python3 navigation.py > output.log 2> errors.log
```

### **Q18**
```bash
df -h && du -sh robot_ws
```

### **Q19**
* **Compression:**
```bash
tar -czvf robot_backup.tar.gz robot_ws
```
* **Extraction:**
```bash
tar -xzvf robot_backup.tar.gz
```

### **Q20**
| Symbol | Purpose | Example |
| :--- | :--- | :--- |
| `\|` | Passes the output of one command as the input to another (`Pipe`) | `ps aux \| grep python` |
| `&&` | Executes the second command only if the first succeeds (`exit status 0`) | `mkdir test && cd test` |
| `\|\|` | Executes the second command only if the first fails (`non-zero exit`) | `cd build \|\| echo "Missing dir"` |
| `&` | Runs the command in the background (`Background`) | `python3 server.py &` |
| `*` | Wildcard (`Wildcard`) matching any sequence of characters (including zero characters) | `rm *.tmp` |
| `$` | References a variable's value (`Variable expansion`) or the end of a line in regex | `echo $HOME` |

---

## **Section C — Advanced Linux commands**

### **Q21**
```bash
find /home -type f -size +500M 2>/dev/null
```

### **Q22**
```bash
awk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt
```

### **Q25**
* **Which link remains functional:** `hardlink.txt` will continue to work, while `symlink.txt` will become a broken symlink (`broken symlink`) pointing to a non-existent file.
* **Reason and relationship between links and Inodes:**
  * Every file in Linux has an `inode` containing its metadata (permissions, owner, size, data block pointers) and a unique `inode` number, whereas a filename is merely a directory entry mapping a name to an `inode` number.
  * A **Hard link** points directly to the exact same original `inode` number; therefore, deleting `original.txt` only decrements the `link count`, and the data remains accessible as long as at least one hard link exists.
  * A **Symbolic link** is a special file that stores a text path (`path`) pointing to `original.txt`; when the target is deleted, the path points to nothing.

### **Q26**
* **Local IP address and network interfaces:**
```bash
ip a
```
* **Connectivity to a remote host:**
```bash
ping -c 4 <remote_ip_or_host>
```
* **Routing table:**
```bash
ip route show
```
* **Open and listening TCP/UDP ports:**
```bash
ss -tulnp
```

### **Q27**
* **List matching files first:**
```bash
find ~/robot_ws/logs -type f -name "*.log" -mtime +7
```
* **Delete them in a separate command:**
```bash
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete
```

### **Q28**
* **CPU usage per process:**
```bash
ps -eo pid,ppid,cmd,%cpu --sort=-%cpu
```
* **RAM usage per process:**
```bash
ps -eo pid,ppid,cmd,%mem,rss --sort=-%mem
```
* **Available memory:**
```bash
free -h
```
* **GPU usage (NVIDIA):**
```bash
nvidia-smi
```
* **Disk usage:**
```bash
df -h
```
* **Top 5 memory-consuming processes:**
```bash
ps aux --sort=-%mem | head -n 6
```

### **Q29**
```bash
#!/usr/bin/env bash

if [ -d "robot_ws" ]; then
  archive_name="robot_ws_backup_$(date +%F).tar.gz"
  tar -czvf "$archive_name" robot_ws
else
  echo "Error: Directory 'robot_ws' does not exist in $(pwd)." >&2
  exit 1
fi
```

### **Q30**
* **Explanation of command components:**
  * `ps aux` : Displays all running processes on the system for all users along with details (`a` all processes attached to a terminal, `u` displays the user and detailed info, `x` includes processes not attached to a terminal).
  * `sort -nrk 3` : Sorts the output numerically (`-n`) in descending/reverse order (`-r`) based on the 3rd column (`-k 3`, which is `%CPU`).
  * `head -n 5` : Takes only the top 5 lines from the sorted result.
* **Modification to sort by memory usage (`%MEM`, which is the 4th column):**
```bash
ps aux | sort -nrk 4 | head -n 5
```

---

## **Section D — Linux permissions and ownership**

### **Q31**
* **Numeric values:**
  * Owner (`rwx`): $4+2+1 = 7$
  * Group (`r-x`): $4+0+1 = 5$
  * Others (`---`): $0+0+0 = 0$
* **a. Meaning of each permission:**
  * `r` (Read): Read the contents of the file.
  * `w` (Write): Modify the contents of the file.
  * `x` (Execute): Run the file as a program/script.
* **b. Can a member of the `robotics` group modify the file?** No, they only have `r-x` (they lack `w`).
* **c. Can a user outside the group execute it?** No, permissions for others are `---`.
* **d. Numeric representation:** `750`.

### **Q32**
| Numeric permission | Symbolic permission |
| :--- | :--- |
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |
| `770` | `rwxrwx---` |
| `640` | `rw-r-----` |
| `555` | `r-xr-xr-x` |
| `600` | `rw-------` |

### **Q33**
* **a. Using numeric permissions:**
```bash
chmod 754 controller.py
```
* **b. Using symbolic permissions:**
```bash
chmod u=rwx,g=rx,o=r controller.py
```

### **Q34**
* **a. Add execute permission for the owner:**
```bash
chmod u+x file
```
* **b. Remove read permission for others:**
```bash
chmod o-r file
```
* **c. Add write permission for the group:**
```bash
chmod g+w file
```
* **d. Final numeric permission:** Starting from `644` (`rw-r--r--`), it becomes `rwxrwxr--`, which is **`774`**.

### **Q35**
* **a. Change owner to `developer`:**
```bash
sudo chown developer robot_ws
```
* **b. Change group to `robotics`:**
```bash
sudo chgrp robotics robot_ws
```
* **c. Apply changes recursively (`recursive`):**
```bash
sudo chown -R developer:robotics robot_ws
```
* **d. Add `developer` to the `robotics` group without removing existing groups:**
```bash
sudo usermod -aG robotics developer
```
* **e. Verify the user's group membership:**
```bash
groups developer
```

### **Q36**
* **Why does `Permission denied` occur despite having `r`?** Because entering a directory (`cd`) or traversing it to access files inside requires execute permission (`x`) on the directory, whereas read permission (`r`) on a directory only allows listing the names of its contents.
* **Difference between a regular file and a directory:**
  * **Regular file:** `r` reads content, `w` modifies content, `x` runs it as a program.
  * **Directory:** `r` lists the names inside it (`ls`), `w` creates/deletes/renames entries inside it (usually requires `x` as well), `x` allows entering it (`cd`) and accessing metadata/files inside it.

### **Q37**
```bash
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f ! -name "*.sh" -exec chmod 644 {} +
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +
```
* **Why is `chmod -R 755 robot_ws` inappropriate?** Because it would make regular non-executable files—such as source files `*.cpp` and configuration files `params.yaml`—executable (`x`), which violates the requirement (`644`) and the principle of `least privilege`.

### **Q38**
* **a. Permission of `test.txt`:** `640` (`rw-r-----`) because the default base permission for regular files is `666` ($666 - 027 = 640$).
* **b. Permission of `test_dir`:** `750` (`rwxr-x---`) because the default base permission for directories is `777` ($777 - 027 = 750$).
* **c. Reason for the difference:** Linux starts from different base permissions: `777` for directories (since `x` is needed to enter them) and `666` for regular files (to avoid making them executable by default), and then subtracts the `umask` value.
* **d. Set default permissions so only the owner has access:**
```bash
umask 077
```

### **Q39**
| Permission | Numeric value | Purpose |
| :--- | :--- | :--- |
| **SUID** | `4000` | Runs an executable file with the permissions of the file's `owner` rather than the user who launched it |
| **SGID** | `2000` | On directories: ensures new files and subdirectories inherit the directory's group; on executables: runs them with the file's group permissions |
| **Sticky bit** | `1000` | On shared directories: prevents users from deleting or renaming files owned by others inside the directory even if they have write permission on the directory |

* **Permission interpretation:**
  * `-rwsr-xr-x` : A regular file with `SUID` enabled (`s` in the owner's execute slot).
  * `drwxrwsr-x` : A directory with `SGID` enabled (`s` in the group's execute slot).
  * `drwxrwxrwt` : A directory with `Sticky bit` enabled (`t` in the others' execute slot).
* **Why is the Sticky bit enabled on `/tmp`?** Because `/tmp` is writable by all users; without it, any user could delete or modify temporary files owned by other users.

### **Q40**
```bash
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

sudo mkdir -p /opt/robot_project
sudo chown -R :robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project

# Default permissions for new files and directories (ACL)
sudo setfacl -R -m g:robotics:rwx,o:--- /opt/robot_project
sudo setfacl -R -d -m g:robotics:rwx,o:--- /opt/robot_project
```

---

## **Section E — Git and real-world troubleshooting**

### **Q41**
* **Working directory:** The actual project folder on your machine where you edit files (`git status` / `git diff`).
* **Staging area (Index):** The preparation area for changes that will be included in the next commit (`git add <file>`).
* **Local repository:** The local Git database inside the `.git` folder that stores the commit history on your machine (`git commit`).
* **Remote repository:** The remote repository hosted on a server like GitHub to share changes with the team (`git fetch` / `git pull` / `git push`).
* **Moving changes from Working Directory to Remote:**
```bash
git add .
git commit -m "Update project files"
git push origin main
```

### **Q42**
* **a.**
```bash
git init
```
* **b.**
```bash
git config user.name "Your Name"
git config user.email "you@example.com"
```
* **c.**
```bash
git add .
```
* **d.**
```bash
git commit -m "Initial commit"
```
* **e.**
```bash
git branch -M main
```
* **f.**
```bash
git remote add origin <repository_url>
```
* **g.**
```bash
git push -u origin main
```

### **Q43**
```bash
git switch -c feature/localization
git add .
git commit -m "Add localization feature"
git push -u origin feature/localization

git switch main
git merge feature/localization
git branch -d feature/localization
```

### **Q44**
* **a. What happened?** The same line was modified differently in two separate branches (`HEAD` and the merged branch `feature/navigation`), and Git could not automatically merge them.
* **b. What does `HEAD` represent?** It represents the tip of the current branch you are merging into (usually `main`).
* **c. Resolving the conflict with the value `1.5`:** Edit the file so it reads `double max_speed = 1.5;` and remove the `<<<<<<<`, `=======`, and `>>>>>>>` markers.
* **d. Commands to complete the merge:**
```bash
git add controller.cpp
git commit
```
* **e. Abort the merge before completing it:**
```bash
git merge --abort
```

### **Q45**
* **Effect of each command individually:**
  * `git reset --soft HEAD~1` : Moves the branch pointer back one commit, keeping changes in both the **Staging Area** and **Working Directory**.
  * `git reset --mixed HEAD~1` (default): Moves the branch pointer back one commit, unstaging changes from the **Staging Area** while keeping them in the **Working Directory**.
  * `git reset --hard HEAD~1` : Moves the branch pointer back one commit and permanently discards changes from both the **Staging Area** and **Working Directory**.
  * `git revert HEAD` : Does not delete any commit from history; instead, it creates a **new commit** that reverses the changes made in `HEAD`, keeping the history intact.
* **Best option after pushing `commit D` to a shared branch:** `git revert HEAD`, because it preserves the integrity of the shared history and avoids forcing team members to rewrite their local history or resolve messy sync conflicts.

### **Q46**
```bash
# 1. Temporarily save tracked changes and untracked files
git stash push -u -m "WIP on feature/slam"

# 2. Switch to main and fix the bug
git switch main
# (Edit files to fix the bug...)
git add .
git commit -m "Fix critical bug on main"

# 3. Return to the feature branch and restore changes
git switch feature/slam
git stash pop
```
* **Difference between `git stash apply` and `git stash pop`:**
  * `git stash apply` applies the stashed changes while keeping a copy of them in the stash list.
  * `git stash pop` applies the stashed changes and then removes them from the stash list once successfully applied.

### **Q47**
* **Scenario A (`git merge feature` on `main`):** Creates a `merge commit` combining `main` and `feature` while preserving the history paths of both branches.
  ```text
  A---B---C-------M (main)
       \         /
        D---E---F (feature)
  ```
* **Scenario B (`git rebase main` on `feature`):** Replays the commits from `feature` on top of the latest commit in `main`, resulting in a linear history with new commit hashes.
  ```text
  A---B---C (main)
           \
            D'---E'---F' (feature)
  ```
* **Which one rewrites history and why it causes issues on a shared branch:** `git rebase` rewrites history (creating brand-new commits with different hashes); applying it to a shared branch causes history divergence and conflicts for teammates who based their work on the old commits.

### **Q48**
* **a. Possible causes of the `403` error:** Expired token/credentials, being logged into a GitHub account that lacks `write` permissions to the repository, or repository/branch permission restrictions.
* **b. Difference between Authentication and Authorization:**
  * **Authentication:** Verifying your identity ("Who are you?").
  * **Authorization:** Verifying your permissions ("What are you allowed to do, such as read or write?").
* **c. Check the remote URL:**
```bash
git remote -v
```
* **d. Can you use your GitHub account password over HTTPS?** No, GitHub deprecated account passwords for Git operations over HTTPS and requires a Personal Access Token (PAT) or SSH.
* **e. Configuring authentication via PAT or SSH:**
  * Via PAT: Enter the Personal Access Token in place of the password when prompted (or store it in a credential manager).
  * Via SSH: Generate a key using `ssh-keygen -t ed25519`, add the public key to your GitHub account, and switch the remote URL to SSH using `git remote set-url origin git@github.com:company/robotics.git`.
* **f. Does successful authentication automatically grant write permission?** No, your identity may be verified, while your role on the repository is `read`-only.
* **g. Does `sudo git push` solve the problem?** No, because the issue relates to GitHub account permissions and remote repository access; `sudo` only elevates local user privileges and can cause ownership issues for local Git keys/files.

### **Q49**
* **a. Find the hashes of deleted commits:**
```bash
git reflog
```
* **b. Restore them:**
```bash
git reset --hard <commit_hash>
```
*(Or create a new branch at that commit: `git checkout -b recovered-branch <commit_hash>`)*
* **c. Recovering uncommitted changes after `git reset --hard`:** Usually cannot be recovered through Git because they were never saved as a commit or referenced blob, unless recovered via file recovery tools, backups, or IDE/editor local history.
* **d. Difference between `git log` and `git reflog`:**
  * `git log` shows the commit history reachable from the current branch.
  * `git reflog` shows a local log of where `HEAD` and branch references have pointed (including commits removed via reset or rebase) for the local retention period.

### **Q50**
1. **Fix directory ownership and permissions without using `chmod 777`:**
```bash
sudo chown -R "$USER:$USER" robot_ws
chmod 755 robot_ws
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f -exec chmod 644 {} +
```
2. **Make the startup script executable:**
```bash
chmod +x scripts/start.sh
```
3. **Sync the local branch with the remote without losing work:**
```bash
git fetch origin
git pull --rebase origin main
```
4. **Prevent tracking of `build/`, `install/`, and `log/`:**
```bash
printf "build/\ninstall/\nlog/\n" >> .gitignore
```
5. **Commit only the intended changes:**
```bash
git add .gitignore config/params.yaml scripts/start.sh
git commit -m "Configure ignores, update params, and make start.sh executable"
```
6. **Push changes to the remote repository:**
```bash
git push origin main
```
7. **Why is running `sudo` with every command or using `git push --force` on `main` a bad practice?**
   * **Overusing `sudo`:** Exposes the system to major security and stability risks if a command or script contains a mistake, and can leave project files owned by `root`, causing permission errors later for normal users.
   * **`git push --force` on `main`:** Can overwrite and erase commits pushed by other team members, breaking the shared main branch history.