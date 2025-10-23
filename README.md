# 🐧 Linux Fox Server Lab

**Author:** John Rex  
**Course:** CS 3423 – Systems Programming (UTSA)  
**Assignment:** Lab 1 – Basic Linux Familiarization with the Fox Servers  

---

## 🧩 Overview
This lab introduced the **UTSA Fox servers** and helped students practice fundamental Linux and terminal skills, including:
- Connecting to Fox servers via SSH and VPN  
- Navigating the Linux file system  
- Using essential CLI commands  
- Editing files with `vi` (VIM)  
- Writing and executing a simple **Bash shell script**

---

## ⚙️ Commands Practiced
```bash
pwd
cd ~
ls -alh
mkdir -p ~/courses/cs3423
vi ~/.vimrc
chmod +x assign0.sh
./assign0.sh <FirstName> <LastName>
zip -jr nlq515.zip assign0.sh assign0_output.txt
scp nlq515@10.100.240.201:~/courses/cs3423/nlq515.zip .
