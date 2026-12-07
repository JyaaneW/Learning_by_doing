# Learning by doing

<p align="center">
  <img src="assets/op.jpg" alt="HeliosK logo" width="880">
</p>

## Create a repository and push

```bash
# update the package list and install github CLI 
sudo apt update
sudo apt install gh

# login
gh auth login

# create a repository om github
gh repo create your-project-name --public

# initialize a Git repository in the current directory
git init

# stage README.md
git add README.md

# create the commit
git commit -m "your commit description"

# name the branch 
git branch -M main

# Add the GitHub repository as a remote named origin
# Replace YOUR_HTTPS_URL with the actual repository URL
git remote add origin YOUR_HTTPS_URL
git remote set-url origin your_target_url

# Push main to GitHub and set its upstream branch
git push -u origin main

# Push subsequent local commits to GitHub
git push

# later
git add README.md
git commit -m "your commit description"
git push
```

## Pull

```bash
# check the remote repository urls
git remote -v
git branch --show-current

# switch to another one
git remote set-url origin your_traget_url

# pull
cd your_target_dir
git switch main
git pull --ff-only origin main
```

## Compare difference

```bash
# tracked files
git diff 768e45b --stat

# untracked files
git status --short --untracked-files=all
```
