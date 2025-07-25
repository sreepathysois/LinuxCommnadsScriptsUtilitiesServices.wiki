# 🧑‍💻 Linux Users, Groups, and Permissions – Practical Walkthrough

This guide helps understand how Linux manages users, groups, and file permissions using a hands-on demo with shared folders.

---

## 👥 1. Where Are User and Group Details Stored?

| File             | Description                                           |
|------------------|-------------------------------------------------------|
| `/etc/passwd`    | User account info (username, UID, GID, home, shell)  |
| `/etc/shadow`    | Encrypted user passwords (only root-readable)        |
| `/etc/group`     | Lists groups and their members                       |
| `/etc/gshadow`   | Secure group info (e.g., group passwords)            |

---

## 🧑‍🤝‍🧑 2. Create Group and Users

We'll create a shared group called `datateam` and two users in it.

### ✅ Create Group

```bash
sudo groupadd datateam 

Create Users and Add to Group

sudo useradd -m -G datateam alice
sudo useradd -m -G datateam bob
-m: creates home directory
-G: adds user to the group 

✅ Set Passwords
sudo passwd alice
sudo passwd bob


📁 3. Create Shared Folder for the Group

✅ Create Folder
sudo mkdir /data-project

✅ Change Group Ownership
sudo chown :datateam /data-project 

✅ Set Group Read/Write Access

sudo chmod 770 /data-project
7 = rwx (read/write/execute) for owner
7 = rwx for group
0 = no access for others 

📄 4. Create and Access Files
✅ As User alice
sudo su - alice
cd /data-project
echo "Alice's work" > alice_notes.txt
✅ As User bob
sudo su - bob
cd /data-project
cat alice_notes.txt  # ✅ Access is allowed📌 5. Enforce Group Ownership for Future Files
Set the SetGID bit so all new files inside inherit the group:

sudo chmod g+s /data-project
Now every file created inside /data-project will automatically belong to datateam. 


<html>
<body>
<!--StartFragment--><h2 data-start="2159" data-end="2193">✅ Summary: What This Demo Shows</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Action | Demonstrates
-- | --
groupadd, useradd | Managing users and groups
/etc/passwd, /etc/group | Location of user/group info
chown, chmod | File and folder ownership and permissions
su, passwd | User switching and password setting
setgid bit | Shared group ownership for collaborative work

</div></div><!--EndFragment-->
</body>
</html>