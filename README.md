# YKey

**ykey** is a CLI utility written in Go for generating encrypted key pairs, signing files, verifying signatures, and doing password-based file encryption and decryption — all locally, and without external servers or cloud "magic".

It ties your keys to your machine. Why? Because why not. Im tired of using GPG

I needed it. You probably don’t. But if you’re do need it, welcome.

---

## Features

* Secure private/public keypair generation tied to your hardware ID
* Password-protected private keys (with optional regen)
* File signing with HMAC-SHA256
* Signature verification using public keys
* Password-based AES file encryption and decryption using PBKDF2
* Works on Linux and Windows
* Totally local: no servers, no nonsense

---

## Installation

Just clone the repo and compile it. No install wizard. No 500 MB Electron bundle.

### Installer
Download or compile the `installer.go` file and run the command:

    chmod +x installer
    
Then run the installer by typing:

    sudo ./installer
    

### Linux

Make sure you have Go installed:

```
sudo pacman -S go  # or apt, or dnf, your pick
```

Clone the repo and build:

```
go build -o ykey main.go
```

Move it somewhere in your `$PATH` if you're fancy:

```
sudo mv ykey /usr/bin/
```

### Windows

Make sure you have Go and PowerShell. Then compile like this:

```
go build -o ykey.exe main.go
```

Or use WSL like a real developer

---

## Usage

### Generate keys

```
ykey generate
```

* Stores encrypted private key and public key to:

  * Linux: `~/.ykey/`
  * Windows: `%APPDATA%\ykey\`
* Prompts for a password (twice). It’s hashed and saved so it can be checked later.

Want to regenerate everything? Use:

```
ykey regen
```

> Note: Regeneration wipes the previous keypair completely.

---

### Sign a file

```
ykey sign example.txt
```

* Prompts for your password
* Saves the signature to `example.txt.ysig`

---

### Verify a signature

```
ykey verify example.txt example.txt.ysig ~/.ykey/public.key
```

Checks the HMAC-SHA256 using the public key. Returns a message saying whether it's valid or not.

---

### Encrypt a file

```
ykey encrypt secret.txt
```

* Encrypts in-place using AES-GCM
* Uses your *decrypted private key* as the password (yes, really)
* Appends a random nonce to the file

---

### Decrypt a file

```
ykey decrypt secret.txt
```

* Extracts the nonce, decrypts the file
* Also in-place

---

## Commands

| Command                        | Description                                   |
| ------------------------------ | --------------------------------------------- |
| `generate`                     | Generate and save a new keypair               |
| `regen`                        | Delete existing keys and generate fresh ones  |
| `sign <file>`                  | Sign a file using your private key            |
| `verify <file> <sig> <pubkey>` | Verify a file and its signature               |
| `encrypt <file>`               | Encrypt file using derived AES key            |
| `decrypt <file>`               | Decrypt file previously encrypted with `ykey` |

---

## File locations

| File          | Description                         |
| ------------- | ----------------------------------- |
| `private.key` | Your encrypted private key          |
| `public.key`  | Your SHA256-based public key        |
| `passwd.hash` | Stored SHA256 hash of your password |

Stored in:

* **Linux**: `~/.ykey/`
* **Windows**: `%APPDATA%\ykey\`

---

## How it works (simplified)

* **Key generation**: Combines your machine ID (MAC or `/etc/machine-id`) with random bytes. Private key is encrypted using your password.
* **Signing**: Uses decrypted private key as HMAC key
* **Verification**: Uses public key as HMAC key (yeah it’s non-standard, but works here)
* **Encryption**: AES-GCM with password-derived key via PBKDF2 (4096 rounds, 32 bytes, SHA1)
* **Decryption**: Reverses above, using nonce from end of file

---

## Dependencies

* [Go](https://golang.org/)
* [gopass](https://github.com/howeyc/gopass) — for password input masking
* `x/crypto/pbkdf2` — for secure key derivation

All included or go-gettable.

---

## Compatibility

Runs on Linux and Windows. Linux is preferred. Windows works, but you’ll cry less using WSL.

---

## License

This project is licensed under GPLv3.

| Freedom           | Description                             |
| ----------------- | --------------------------------------- |
| Use               | For any purpose                         |
| Study & modify    | Yep, source is right here               |
| Share             | Forks welcome, contributions tolerated  |
| No tivoization    | Hardware locks not allowed              |
| Source disclosure | You share it? Then share the source too |
| DRM-free forever  | Encrypt your files, not your freedom    |

The `.ysig` and `.key` files this generates are yours. The files you sign or encrypt? You can license those however you want.

Read the license [here](LICENSE)

---
