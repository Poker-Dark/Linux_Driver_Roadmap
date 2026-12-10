#这里是对git部分内容的补充，主要为一些基础\
1.对git的理解\
git是一个分布式版本控制器，主要用于管理版本的历史\
可以记录每一次代码的修改及历史版本，同时创建不同的分支方便管理\
2.git的三个区域\
工作区：实际编写和修改代码的地方\
暂存区:准备提交的修改，即git add后添加到的地方\
本地版本库：git commit后进入，用于保存记录\
远程仓库：git push 即类似于GitHub\
3.创建仓库和基本操作
git init 将当前目录初始化为git仓库\
git status 查看文件状态：\
Untracked:尚未被追踪的文件，在工作区创建的文件，并没有进入暂存区\
modified:已跟踪文件被修改，即进入暂存区后被修改的文件\
Staged:在工作区修改后的文件进入暂存区（可以是被提交过的文件）\
git add 添加文件（.则表示添加当前目录下的修改）\
git commit 提交，一般与-m搭配使用，创建一次本地提交 加上-a可以提交所有修改后的追踪文件但可能会提交无效文件，一般情况下还是加上-m(将提交信息和命令放在同一行显示)使用\
git log 查看提交历史（后面加--oneline则进入简洁模式) -p 显示提交所引入的差异，方便代码审阅 -num 可以限制显示的日志数量 --stat简略显示提交统计信息 \
--pretty 以其他格式显示提交历史信息,搭配format，short，online，full，fuller使用 --since和--unitl按照时间作为限制 -S 只接受并显示一个字符串的提交记录\
git diff 查看工作区与暂存区的差异,查看尚未暂存的修改，可以查看是否有漏添加的修改内容\
git diff -staged 查看暂存区与最近一次提交的差异，查看已暂存但尚未提交的修改\
git restore +文件 丢弃工作区中的修改，恢复文件在暂存区内的版本;没有暂存则恢复到最近一次提交的版本\
git restore --staged 取消暂存，将文件从暂存区内移出，保留工作区内的修改\
4.git分支\
实现不同功能在不同分支上独立开发\
git branch 查看分支\
git branch uart 创建uart分支\
git switch uart 切换到uart分支\
git switch -c uart 创建并切换到uart分支\
git branch -d uart 删除已合并的分支\
合并分支：先切换到主分支 git switch main 再git merge uart （git merge后面的是需要合并的分支）\
即先切换到目标分支，再执行合并指令 同时如果发生合并冲突，需要手动解决冲突，再添加修改并提交 \
5.远程仓库管理\
git remote -v 查看远程仓库\
git remote add origin 仓库地址\
git push -u origin main 推送\
git clone 克隆远程仓库,将远程仓库复制到本地\
git fetch 获取远程更新,但不自动合并到当前分支\
git pull 获取远程更新并自动合并到当前分支\
6..gitignore文件\
添加文件内容：\
*.o 忽略所有.o文件\
*.log 忽略日志文件\
build\忽略build目录\
已经被追踪的文件，不会因为后来被添加到gitignore文件就自动停止追踪\
此时使用 git rm --cached 将文件从跟踪索引中删除\


