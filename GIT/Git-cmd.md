# Welcome to the super-wiki GIT COMMAND !

### 1、常用命令
git diff                      # 对比工作区和本地仓库<br>
git diff --cached             # 对比缓存区和本地仓库<br>
git log                       # 查看当前版本之前所有的提交记录<br>
git reflog                    # 查看所有的提交记录<br>
git log -n 2                  # 显示最近几条数据<br>
git log -p                    # 对比每提交的差异<br>
git log --format="%an:%ae:%s" # 自定义输出格式<br>
git reset --hard 版本号        # 回滚到指定版本<br>
git chekout --file            # 将文件回滚到最近的一次提交<br> 
git status                    # 查看状态<br>
git reset HEAD file           # 拉取最近一次提交到版本库的文件到暂存区，该操作不影响工作区<br>

#### 工作区必须有变动 保存开发状态
git stash                 # 快照<br>
git stash pop             # 恢复并删除快照<br>
git stash list            # 查看所有快照<br>
git stash apply stash{id} # 恢复指定快照<br>
git stash drop            # 删除快照<br>
git branch                # 查看分支<br>
git branch dev            # 创建dev分支<br>
git checkout dev          # 切换到dev分支<br>
git branch -d dev         # 删除分支<br>
git checkout -b dev1      # 创建分支并切换分支<br>
git merge dev             # 合并分支,在master主分支上执行，(将dev的代码合并到master)

#### 冲突处理的原则 
/**<br>
1、合并时间不能太长,一般2-3天合并一次<br>
2、完成一个小功能合并一次<br>
3、合并的时候所有人都要在<br>
**/

git checkout -b dev origin/dev  #克隆分支,指定以origin/dev为模板创建一个分支<br>
git checkout --delete origin    #删除远程仓库的分支<br>

git tag                             # 查看标签<br>
git tag -a name -m '提交信息'         # <br>
git tag -a name -m '提交信息' hash值  # 以哈希值为模板创建一个标签tag<br>
git tag -d name                     # 删除本地tag<br>
git push origin :refs/tags/v0.5     # 删除远程仓木的tag(给远程仓库推送了一个空的tag<br>



