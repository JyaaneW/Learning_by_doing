# Learning by doing

<p align="center">
  <img src="assets/op.jpg" alt="HeliosK logo" width="880">
</p>

## Git

### Create a repository and push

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
git remote set-url origin YOUR_HTTPS_URL

# Push main to GitHub and set its upstream branch
git push -u origin main

# Push subsequent local commits to GitHub
git push

# later
git add README.md
git commit -m "your commit description"
git push
```

### Pull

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

### PR
```bash
git switch -c feature/your_PR_name
git status
git add ./
git diff --cached --stat
git commit -m "your description"
git fetch origin
git rebase origin/main
git push -u origin feature/your_PR_name
```
Then create a PR on GitHub.

Open the repository, then go to `Pull requests` → `New pull request`.

### Compare difference

```bash
# tracked files
git diff commit_hash --stat

# untracked files
git status --short --untracked-files=all
```

## Ptr

```bash
# 类型别名声明
using Scene = ibm::GeometryScene<Dim, MemorySpace>;
# 创建智能指针，GeometryScene<Dim>>为指定的类型，Dim在编译时指定，scene指向这个类型的几何场景对象，()表示没有传入参数，后续可操作智能指针添加对象
auto scene = std::make_shared<GeometryScene<Dim>>();
# 使用共享指针
std::shared_ptr<ibm::GeometryScene<Dim, MemorySpace>> ibm_scene
# 独占智能指针
auto p = std::make_unique<int>(10);
```

## PBS

```bash
# 查询排队情况
qstat -Q
qstat -Qf batch
qstat -r
qstat -a
# 提交作业
qsub laser_2d.pbs
# 查看作业运行情况
qstat -u "$USER"
# 查看日志文件
cat heliosk_laser.log
#同步结果文件
rsync -avz \
  sugon:~/HeliosK/output/ \
  /mnt/hgfs/D/linux_windows/
# 取消作业
qdel 166835.admin1
```
