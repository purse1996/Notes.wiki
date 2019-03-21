### Git的一些基本概念
Git项目三种状态**已提交(committed)、已修改(modified)和已暂存(staged)**，已提交表示数据已经安全的保存在本地数据库中。 已修改表示修改了文件,但还没保存到数据库中。已暂存表示对一个已修改文件的当前版本做了标记,使之包含在下次提交的快照中。

对应Git项目的三个工作区域**Git仓库、工作目录以及暂存区域。**
**基本的 Git 工作流程如下:**
*  在工作目录中修改文件。
*  暂存文件,将文件的快照放入暂存区域。
*  提交更新,找到暂存区域的文件,将快照永久性存储到 Git 仓库目录
### Git基础命令
1. 配置用户信息
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```
2. 建立仓库，最常用命令
```
$ git init                 # 初始化仓库
$ git add file             # 添加文件到暂存区
$ git commit -m 'initial project version'   # 把暂存区的文件提交到仓库，' '内是注释
``` 
3. 查看仓库内文件状态
```
$ git status      
```
工作目录下的每一个文件都不外乎这两种状态:**已跟踪或未跟踪。** 已跟踪的文件是指那些被纳入了
版本控制的文件,在上一次快照中有它们的记录,在工作一段时间后,它们的状态可能处于**未修改,已修改或已**
**放入暂存区。** 工作目录中除已跟踪文件以外的所有其它文件都属于未跟踪文件,它们既不存在于上次快照的记
录中,也没有放入暂存区。

4. 忽略文件

一般我们总会有些文件无需纳入 Git 的管理,也不希望它们总出现在未跟踪文件列表。 通常都是些自动生成的文
件,比如日志文件,或者编译过程中创建的临时文件等。 在这种情况下,我们可以创建一个名为 .gitignore
的文件,列出要忽略的文件模式。

一个很好的库，包含了很多种项目和语言:https://github.com/github/gitignore

5. 查看已暂存和未暂存修改
```
git diff             # 查看尚未暂存的文件更新了哪些部分
git diff --staged    # 查看已暂存的还未提交的文件更新了哪些部分
```
6. 移除文件
```
# 1）在仓库取消跟踪并删除该文件
git rm file
# 2) 在仓库取消跟踪该文件但不删除
git rm --cached file
```
7. 文件改名
```
git mv file_from file_to
```
8. 查看提交历史
```
git log         # 详细列出提交时间和提交说明等等等信息
git log -p      # 显示每次提交内容的差异
git log --stat  # 每次提交简略的统计信息
git log --pretty=oneline # 将每次提交放在一行当中显示
```
9. 撤销操作
```
git reset HEAD file   # 取消暂存
git checkout -- file  # 撤销对文件的修改
```
10. 远程仓库使用
```
git clone https://github.com/schacon/ticgit  # 克隆远程仓库到本地
git remote add origin https://github.com/purse1996/multiThreads.git # 链接远程库
git remote -v       # 显示需要读写远程仓库使用的 Git 保存的简写与其对应的 URL
git fetch [remote-name]  #从远程仓库拉取所有你还没有的数据
git push [remote-name] [branch-name] # 把本地[branch-name]推送到[remote-name]
git remote show origin  # 看某一个远程仓库的更多信息
git pull     # git fetch 和 git merge 命令的组合体
git push -u origin master -f  # 强制使用本地库,覆盖远程库
```
11. 打标签
```
git tag          # 列出标签
git tag <tagname> # 轻量标签
git tag -a <tagname> -m 'my version 1.4'  # 附注标签， ' '内是标签信息
git push origin <tagname>   # 需要显式把本地标签推送到共享服务器上
git tag -d <tagname>        # 删除标签
```
12. 别名
```
$ git config --global alias.ci commit    # git commit 就等价于 git ci
```
13. 版本回退
```
git reset --hard HEAD^          # master指针回退到上一个提交的对象，HEAD^^回退到上面第二个，以此类推
git reset --hard <commit-id>    # master指针回退到commit-id处提交的队形，可以由git log查看提交历史
```
14. 可视化
```
gitk --all     # 查看提交历史
git gui        # 用来制作提交的工具
```
15. 更新.gitignore file
```
git rm -r --cached .//清空缓存
git add .//重新提交
git commit -m "update .gitignore"
```
### Git分支
Git分支模型是Git中最重要的特性之一了。先介绍一下Git保存数据过程：
在进行提交操作时，Git 会保存一个提交对象（commit object）。该提交对象会包含一个**指向暂存内容快照的指针**，包含了作者的姓
名和邮箱、提交时输入的信息以及**指向它的父对象的指针**。

Git 的分支，其实本质上仅仅是指向提交对象的可变指针。 Git 的默认分支名字是 master。 在多次提交操作之
后，你其实已经有一个指向最后那个提交对象的 master 分支，或者说master指针。下图代表了一个仓库的提交过程：A----->B----->C，其中master代表当前分支的指针，HEAD代表当前仓库指向的分支，下面会进一步解释
![Git提交过程](https://raw.githubusercontent.com/wiki/purse1996/Notes/1.PNG)

1. 创建新的分支
```
git branch testing
```
此时只创建了分支，所以HEAD指针仍指向master
```
git log --oneline --decorate    # 查看分支指向的对象
```
2. 分支切换：举个例子说明使用分支的好处是:假设master分支是你最重要分支，其中代码是经过测试稳定的，当你在想要开辟新的功能，你就可以新创建一个分支，在该分支进行修改并提交，当前分支的操作不会影响master分支，你可以随时切换回去，直到在该分支测试功能稳定后合并到maste分支；

分支切换前
![](https://raw.githubusercontent.com/wiki/purse1996/Notes/2.PNG)

分支切换后
```
git checkout testing
```
![](https://raw.githubusercontent.com/wiki/purse1996/Notes/3.PNG)

查看你的提交历史、各个分支的指向以及项目的分支分叉情况
```
$ git log --oneline --decorate --graph --all 
```
3. 分支建立与合并
```
git checkout -b testing       # 分支建立和分支合并

### 合并testing分支到master上，实际上相当于移动maste指针指向testing指针指向的位置
git checkout master
git merge testing

### 删除testing分支
git branch -d testing        

### 冲突解决， 所谓冲突解决即如果在两个分支同时对某个文件进行了修改，就无法直接合并这两个分支，需要手动选择一个版本

### 查看所有分支
git branch              # 查看所有分支
git branch --merged     # 查看已经合并分支
git branch --no-merged  # 查看还未合并的分支
```
4. 远程分支。从远程clone到本地后，默认存在两个分支一个是(remote)/(branch)，一个是(branch)
![](https://raw.githubusercontent.com/wiki/purse1996/Notes/7.PNG)
```
git remote show (remote)    # 获取远程分支的信息

### 远程分支的名字为(remote)/(branch)，默认的remote为origin
git clone -o (remote_name)      # 手动修改remote的名字

git fetch origin            # 拷贝远程服务器中本地没有的内容，更新本地数据库
git push (remote) (branch)  # 把本地branch分支推送到remote分支中                                                                                                                                      
```
5. 变基, 变基操作其实和分支合并的功能是相同的。
对于这样的分支：
![](https://raw.githubusercontent.com/wiki/purse1996/Notes/4.PNG)

采用分支合并后：
```
git checkout master
git merge experiment
```
![](https://raw.githubusercontent.com/wiki/purse1996/Notes/6.PNG)


采用变基后
```
git checkout experiment
git rebase master
```
![](https://raw.githubusercontent.com/wiki/purse1996/Notes/5.PNG)