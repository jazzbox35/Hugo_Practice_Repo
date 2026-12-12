DESCRIPTION="Set up and debug GitHub SSH auth (known_hosts + config) and fix libcrypto key-load errors caused by key-type/name mismatch."

# GitHub SSH setup & fix (known-good recipe)

This documents exactly what I did to make SSH auth + git operations work from this environment.

## 0) Preconditions
- You have a private key in an env var `GITHUB_SSH_KEY` (OpenSSH private key text).
- You have the repo URL in `GITHUB_REPO_URL`.
- Do **not** print the key material to logs.

## 1) Create `~/.ssh` with correct permissions
```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

## 2) Install the private key (important: correct filename)
### Symptom
If you see:
- `Load key "...": error in libcrypto`
- `Permission denied (publickey).`

### Root cause I hit
The provided key was **ECDSA nistp384**, but I initially wrote it to `~/.ssh/id_ed25519`.
In this environment, that mismatch produced a libcrypto load failure.

### Fix
Write the key to `~/.ssh/id_ecdsa` (or any filename) and ensure permissions are strict:
```sh
# Example: write from environment variable
printf "%s" "$GITHUB_SSH_KEY" > ~/.ssh/id_ecdsa
# Make sure it ends with a newline (optional but safer):
printf "\n" >> ~/.ssh/id_ecdsa
chmod 600 ~/.ssh/id_ecdsa
```

Optional sanity checks (should NOT reveal secrets):
```sh
ssh-keygen -l -f ~/.ssh/id_ecdsa   # prints fingerprint of the public key
```

## 3) Pin GitHub host keys (avoid interactive prompts)
```sh
ssh-keyscan -t rsa,ecdsa,ed25519 github.com 2>/dev/null | sort -u > ~/.ssh/known_hosts
chmod 644 ~/.ssh/known_hosts
```

## 4) Force SSH to use the installed key
```sh
cat > ~/.ssh/config <<'CFG'
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ecdsa
  IdentitiesOnly yes
  StrictHostKeyChecking yes
  UserKnownHostsFile ~/.ssh/known_hosts
CFG
chmod 600 ~/.ssh/config
```

## 5) Test authentication
```sh
ssh -o BatchMode=yes -T git@github.com
```
Expected output (exit code is typically 1, that’s fine):
- `You've successfully authenticated, but GitHub does not provide shell access.`

## 6) If the key text is oddly wrapped
If `ssh-keygen` can’t parse the key but the header looks like `-----BEGIN OPENSSH PRIVATE KEY-----`,
regenerate a canonical wrapped version by decoding+re-encoding the base64 payload (no semantic change).
(Implementation detail: I did this once to ensure a trailing newline and standard wrapping.)
