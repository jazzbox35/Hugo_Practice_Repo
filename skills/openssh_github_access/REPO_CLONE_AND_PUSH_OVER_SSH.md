DESCRIPTION="Clone/switch a repo remote to SSH and verify fetch/push using BatchMode." 

# GitHub repo workflow: clone + push over SSH

This is the exact sequence I used after SSH auth worked.

## 1) Clone the repo
```sh
git clone "$GITHUB_REPO_URL" ~/Hugo_Practice_Repo
cd ~/Hugo_Practice_Repo
```

## 2) Ensure `origin` uses SSH (not HTTPS)
Check current origin:
```sh
git remote -v
```

If it’s HTTPS (`https://github.com/OWNER/REPO`), convert to SSH:
```sh
ORIGIN=$(git remote get-url origin)
if echo "$ORIGIN" | grep -q '^https://github.com/'; then
  PATH_PART=${ORIGIN#https://github.com/}
  PATH_PART=${PATH_PART%.git}
  git remote set-url origin "git@github.com:${PATH_PART}.git"
fi

git remote -v
```

## 3) Verify fetch works over SSH
```sh
GIT_SSH_COMMAND='ssh -o BatchMode=yes' git fetch origin
```

## 4) Verify push permission (safe: dry-run)
```sh
BR="ssh-perm-test-$(date +%Y%m%d%H%M%S)"
GIT_SSH_COMMAND='ssh -o BatchMode=yes' git push --dry-run origin HEAD:refs/heads/$BR
```
If that returns exit code 0, push permissions are OK.

## 5) Make a change and push a branch
Example (README change):
```sh
cd ~/Hugo_Practice_Repo

git status -sb

git checkout -b iter-readme-hello-success
printf "\nHello Success from Iter!\n" >> README.md

git add README.md
git commit -m "Add Hello Success from Iter to README"

GIT_SSH_COMMAND='ssh -o BatchMode=yes' git push -u origin iter-readme-hello-success
```

## 6) (Optional) Fast-forward merge into main and push main
Only do this if you’re allowed to push to main:
```sh
cd ~/Hugo_Practice_Repo

git fetch origin

git checkout main
# ensure main exactly matches origin/main before merging
# (avoids accidental local divergence)
git reset --hard origin/main

# fast-forward merge from your branch
git merge --ff-only iter-readme-hello-success

GIT_SSH_COMMAND='ssh -o BatchMode=yes' git push origin main
```
