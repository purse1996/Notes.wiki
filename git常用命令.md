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
