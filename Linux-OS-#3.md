# **IMPORT THINGS TO REMEMBER IN LINUX**
1. Linux has super-user called root - from where you can create, modify, delete accounts and make changes to the system config files

2. Case Sensitivity: File and directory names are case-sensitive (File.txt and file.txt are different).

3. Avoid using spaces when creating files and directories. It does not like space. Indeed we can use hyphens or Dash 

4. Linux karel is not an operating system, it is a small software within linux OS that takes commands from users and pass them to system 

5. hardware or peripherals

6. Linux is mostly CLI not GUI ( CLI = Command line interface GUI = graphical user interface)

7. It is very flexible 

8. Hierarchical Structure: Files and directories are organized in a tree-like structure starting at /.

9. Everything is a File: In Linux, everything is treated as a file, including hardware devices, directories, and even sockets.

10. File Permissions: Each file has specific permissions for the owner, group, and others (read, write, execute).




**Access to Linux System **
Console 
Remote - most of the time we use it over the network -  ‘command line’ - SSH built-in clint + IP address. 
How to connect to linux machin from mac: 
Command line: through terminal 
Ssh - l  (username)  (IP-address) / 
Ssh - l  (IP-address)
Ssh
Pwd 



**How to get the ip address of the linux machine **
Ifconfig
Ip addr


**How do we know where we are from symbols in command line **
Hash - its for root 
$ = anyone else login 
Control + c = To get the Prompt back 
- whoami = to find the user 
- hostname = it will show of my machine name
- Control + c = to get the prompt back 
- top arrow means - control from keyboard 



**What is a file system**
It is a system used by an OS to manage files - how data is saved or retrieved. 
OS store the files and directory is an organised and structure way
Prefine folders in os

**Linux file system **
Cd / = from root directory  to any directory 
Cd / = to bring back to root
Ls -l = will show all the file and folder in the directory 
In windows - everythings start from ‘D’
In Linux - everything start from ‘/’

## **Changing Permissions**
You can modify file permissions using the chmod command.

Symbolic Mode
Change permissions using letters:

u = owner

g = group

o = others

a = all (owner, group, and others)




# **File System Structure in Linux: **
1. / (Root Directory)
The top-most directory in the file system.
All other directories, files, and devices are accessed from here.
Only the superuser (root) has unrestricted write access to the root directory.

2. /bin (Binaries)
Contains essential command binaries (executables) needed for the system to boot and operate.
Commands like ls, cat, cp, and mv are located here.

3. /sbin (System Binaries)
Holds system administration binaries required for system boot, repair, and recovery.
Examples include fsck, reboot, and ifconfig.

4. /etc (Configuration Files)
Contains configuration files and scripts for system-wide settings.
Examples: /etc/fstab, /etc/passwd, /etc/hostname.

5. /home (Home Directories)
Contains user-specific directories, where personal files, configurations, and data are stored.
Each user has a directory, e.g., /home/username.

6. /root (Root User's Home)
Home directory for the superuser (root).
Separate from /home to ensure critical administrative access in emergencies.

7. /lib and /lib64 (Libraries)
Contains shared libraries needed by binaries in /bin and /sbin.
Equivalent to .dll files in Windows.
- strace -e open pwd which library is used for which command 

8. /usr (User System Resources)
Stores user-installed software and additional utilities.
/usr/bin: Non-essential command binaries.
/usr/sbin: Non-essential system binaries.
/usr/lib: Libraries for /usr/bin and /usr/sbin.
/usr/share: Architecture-independent files like documentation.

9. /var (Variable Data)
Stores files that change frequently during system operation.
/var/log: System log files.
/var/tmp: Temporary files preserved between reboots.
/var/spool: Data for tasks like printing and mail queues.

10. /tmp (Temporary Files)
Used for temporary files created by users and processes.
Files are often deleted at system reboot.

11. /dev (Devices)
Contains special device files representing hardware (e.g., /dev/sda for disks, /dev/null).
Enables interaction with devices as though they were files.

12. /mnt (Mount Points)
Temporary mount point for external file systems, such as USB drives or network shares.

13. /media (Removable Media)
Automatically mounted removable media like CDs, USB drives, and SD cards.

14. /opt (Optional Software)
Used for installing optional or third-party software.

15. /proc (Process Information)
Virtual file system providing information about running processes and the kernel.
Example: /proc/cpuinfo, /proc/meminfo.

16. /sys (System Information)
Virtual file system that provides information and configuration options for hardware.

17. /srv (Service Data)
Contains data for system services like web servers (e.g., /srv/www).

18. /boot (Boot Files)
Contains files needed for booting the system, such as the kernel (vmlinuz) and bootloader configurations.

19. /run (Runtime Data)
Holds transient data required during runtime, such as process IDs and sockets.
Files here are typically cleared at reboot.






# **list of commonly used Linux commands**


`_1. Basic File and Directory Commands_`

ls: Lists files and directories in the current directory.
Example: ls -l (detailed list view)

cd: Changes the current directory.
Example: cd /home/user

pwd: Displays the current working directory.

mkdir: Creates a new directory.
Example: mkdir myfolder

rmdir: Deletes an empty directory.
Example: rmdir myfolder

rm: Deletes files or directories.
Example: rm -r myfolder (removes a directory recursively)

cp: Copies files or directories.
Example: cp file1 file2

mv: Moves or renames files or directories.
Example: mv oldname newname

touch: Creates an empty file.
Example: touch newfile.txt

find: Searches for files in a directory hierarchy.
Example: find /home -name "*.txt"


`_2. Viewing and Editing Files_`

cat: Displays the content of a file.
Example: cat file.txt

less: Views a file one screen at a time.
Example: less file.txt

head: Displays the first few lines of a file.
Example: head -n 5 file.txt

tail: Displays the last few lines of a file.
Example: tail -n 10 file.txt

nano: A simple text editor.
Example: nano file.txt

vim: A powerful text editor.
Example: vim file.txt



`_3. File Permissions and Ownership_`

chmod: Changes file permissions.
Example: chmod 755 file.txt

chown: Changes file ownership.
Example: chown user:group file.txt

ls -l: Displays file permissions and ownership.


`_4. Process Management_`

ps: Lists active processes.
Example: ps aux

top: Displays running processes in real time.

kill: Sends a signal to terminate a process.
Example: kill 1234 (where 1234 is the process ID)

htop: Interactive process viewer (more user-friendly than top).


`_5. Networking_`

ping: Tests connectivity to a host.
Example: ping google.com

ifconfig: Displays network configuration (deprecated, replaced by ip).
Example: ifconfig

ip: Displays/manages IP addresses and routing.
Example: ip addr show

netstat: Shows network connections (deprecated, use ss).

curl: Transfers data from or to a server.
Example: curl http://example.com/

wget: Downloads files from the web.
Example: wget http://example.com/file.txt


`_6. System Information_`

uname: Displays system information.
Example: uname -a

df: Shows disk space usage.
Example: df -h (human-readable format)

du: Displays disk usage of files/directories.
Example: du -sh folder/

free: Displays memory usage.
Example: free -m

uptime: Shows how long the system has been running.

who: Displays logged-in users.

hostname: Displays or sets the hostname of the system.

`_7. Archiving and Compression_`

tar: Archives files.
Example: tar -cvf archive.tar folder/

gzip: Compresses files.
Example: gzip file.txt

gunzip: Decompresses .gz files.
Example: gunzip file.txt.gz

zip: Creates a zip archive.
Example: zip archive.zip file1 file2

unzip: Extracts files from a zip archive.
Example: unzip archive.zip


`_8. User Management_`

whoami: Displays the current user.

adduser: Adds a new user.
Example: sudo adduser username

passwd: Changes the password of a user.
Example: passwd username

su: Switches to another user.
Example: su username

sudo: Runs a command as the superuser.
Example: sudo apt update

`_9. Package Management (Debian/Ubuntu-based Systems)_`

apt update: Updates the package list.

apt upgrade: Upgrades installed packages.

apt install: Installs a package.
Example: sudo apt install package_name

apt remove: Uninstalls a package.
Example: sudo apt remove package_name

For RedHat-based systems, use yum or dnf instead of apt.


`_10. Disk Management_`

fdisk: Partition management tool.

mount: Mounts a filesystem or device.
Example: mount /dev/sda1 /mnt

umount: Unmounts a filesystem or device.
Example: umount /mnt

blkid: Displays block device information.



`_11. Shell and Scripting_`

echo: Prints text to the terminal.
Example: echo "Hello, world!"

alias: Creates a shortcut for a command.
Example: alias ll='ls -la'

history: Shows previously executed commands.





## Changing Permissions
You can modify file permissions using the chmod command.
Symbolic Mode
Change permissions using letters:
u = owner
g = group
o = others
a = all (owner, group, and others)







The string drwxr-xr-x is a representation of file permissions in Unix/Linux systems. Each character in the string has a specific meaning, divided into 4 parts:

## Breaking it Down
1. The First Character: File Type
d: Indicates a directory.
-: Indicates a regular file.
l: Indicates a symbolic link.
Other possible types include:
b: Block device
c: Character device
s: Socket
p: Named pipe (FIFO)
In this case:
d means it's a directory.
2. The Next 9 Characters: Permissions
These are divided into 3 groups of 3 characters (owner, group, others).
Format:
lua
Copy code
rwxr-xr-x
| | | | |
| | | | +--- Permissions for "others" (anyone not the owner or in the        group).
| | | +----- Permissions for the "group" (users in the same group as the file owner).
| | +------- Permissions for the "owner" (the user who owns the file).

Each group can include the following permissions:
r (read): Permission to read the file or list the directory contents.
w (write): Permission to modify the file or directory (e.g., create/delete files in it).
x (execute): Permission to execute the file (if it's a script or program) or access the directory.
If a permission is missing, it's replaced with -.
Breakdown in rwxr-xr-x:
rwx (owner):
r: Read
w: Write
x: Execute
The owner can read, write, and execute the file or directory.
r-x (group):
r: Read
-: No write permission
x: Execute
Users in the group can read and execute, but not write.
r-x (others):
Same as the group: read and execute only.
3. Example Interpretation:
drwxr-xr-x:
A directory (d).
Owner has read (r), write (w), and execute (x) permissions.
Group members have read (r) and execute (x) permissions, but no write permission (-).
Others (everyone else) also have read (r) and execute (x) permissions, but no write permission (-).



## Navigate to file system: 
Cd 
Pwd = which directory i am currently in (Print Working Directory)
Ls = list = list of directory 

Ls -l
Cd /
“ - “ = file 
“ d “= directory / folder


cd .. = one backward 

Cd / = root folder 


### Linux file and directory properties 

Ls -l

d= start with = a directory 
l = start with = a link 
- = start with = a file



# Linux file type 
“-” = regular file = text files , executable file, images , video etc, it can contain any kind of data
“d”  = directory / folder
“l”  = link = link to other file = 2 types = soft link , hard link 
“c”  = Special file or device file = hardware devices = os created as a file= 
“s”  = socket = network communication 
“p”  = named pipe = FIFO = INTERPROCESS COMMUNICATION 
“b”  = block device = external devices = hard drive / usb drive 


### What is ROOT 
3 types 
Root Account: “root” is an account or a user account on linux machine and it is the most powerful account which has access to all commands and files / administer account 
Root as “/” = the very directory in Linux is also referred as root directory.
Root home directory = the root user account alos has a directory located /root  which is called root home directory 

### Change password: 
Command = passwd userid

If we type only ‘passwd’ command - it will change my root password. So always use -  
‘passwd userid’   password with user id 


### File System paths 
Absulate path 
Relative Path

