# SSH Basics and Secure Remote Access

I learned the basics of SSH and how it is used to securely access a remote system.

## What I Learned

* What SSH is
* SSH default port (22)
* How to connect to a remote system
* SSH authentication
* SSH key pairs
* Public key and private key
* ED25519 SSH keys
* Basic SSH security practices

## Commands I Practiced

```bash
ssh -V
```

```bash
ssh-keygen -t ed25519
```

```bash
ls -la ~/.ssh
```

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

## SSH Key Files

```text
id_ed25519      → Private Key
id_ed25519.pub  → Public Key
```

The private key should always be kept secret.

## Evidence

I have added screenshots of my terminal practice and handwritten notes to show my practical work.

## Key Takeaway

SSH provides secure and encrypted remote access to systems and is commonly used for Linux server administration.
