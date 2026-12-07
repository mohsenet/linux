### Remove user

```bash
sudo userdel -r username

# Verify the User is Deleted
id username
```

---

#### Recommended method

For ordinary user deletion in Ubuntu 26.04

This removes the user account, home directory and mail spool.
```bash
sudo deluser --remove-home username
```

Verify Deletion
```bash
id username
```
