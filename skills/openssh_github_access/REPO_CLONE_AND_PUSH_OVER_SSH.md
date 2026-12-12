DESCRIPTION="Clone/switch a repo remote to SSH and verify fetch/push using BatchMode." 

# Repo workflow: clone + push over SSH (cold-start safe)

This avoids hardcoding a specific repo directory name.

## 0) Choose a local checkout directory
Use a consistent local folder name such as `Github_shared_repo`:
```sh
REPO_DIR=~/Github_shared_repo
```

## 1) Clone
```sh
REPO_DIR=~/Github_shared_repo

git clone "$GITHUB_REPO_URL" "$REPO_DIR"
cd "$REPO_DIR"
```

## 2) Ensure `origin` uses SSH (not HTTPS)
```sh
git remote -v
```

If origin is HTTPS (`https://github.com/OWNER/REPO(.git)`), convert it:
```sh
ORIGIN=$(git remote get-url origin)
if echo "$ORIGIN" | grep -q '^https://github.com/'; then
  PATH_PART=${ORIGIN#https://github.com/}
  PATH_PART=${PATH_PART%.git}
  git remote set-url origin "git@github.com:${PATH_PART}.git"
fi

git remote -v
```

## 3) Verify fetch works over SSH (non-interactive)
```sh
GIT_SSH_COMMAND='ssh -o BatchMode=yes' git fetch origin
```

## 4) Verify push permission (safe, no side effects)
```sh
BR="ssh-perm-test-$(date +%Y%m%d%H%M%S)"
GIT_SSH_COMMAND='ssh -o BatchMode=yes' git push --dry-run origin HEAD:refs/heads/$BR
```
Exit code `0` means you have push permissions.

## 5) Example: README change + push
```sh
REPO_DIR=~/Github_shared_repo
cd "$REPO_DIR"

git checkout -b iter-readme-hello-success
printf "\nHello Success from Iter!\n" >> README.md

git add README.md
git commit -m "Add Hello Success from Iter to README"
GIT_SSH_COMMAND='ssh -o BatchMode=yes' git push -u origin iter-readme-hello-success
```

## 6) Optional: fast-forward merge to `main` and push
Only do this if you’re allowed to push to `main`:
```sh
REPO_DIR=~/Github_shared_repo
cd "$REPO_DIR"

git fetch origin

git checkout main
# keep local main identical to origin/main before merging

git reset --hard origin/main

git merge --ff-only iter-readme-hello-success
GIT_SSH_COMMAND='ssh -o BatchMode=yes' git push origin main
```
