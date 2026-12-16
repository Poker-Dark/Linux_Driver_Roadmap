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
git commit 提交，创建一次本地提交 加上-a可以提交所有修改后的追踪文件但可能会提交无效文件，一般情况下还是加上-m(将提交信息和命令放在同一行显示)使用\
git log --graph --oneline 方便查看分支状态及提交\
git log 查看提交历史（后面加--oneline则进入简洁模式) -p 显示提交所引入的差异，方便代码审阅 -num 可以限制显示的日志数量 --stat简略显示提交统计信息 \
--pretty 以其他格式显示提交历史信息,搭配format，short，online，full，fuller使用 --since和--unitl按照时间作为限制 -S 只接受并显示一个字符串的提交记录\
git blame 逐行检查文件的每一行，找出最后一次是被哪个提交，谁，什么时候改的,其后可以加文件或者文件具体的行数\
通常与git show+哈希配合使用，具体查看最后一次提交的具体信息\
git diff 查看工作区与暂存区的差异,查看尚未暂存的修改，可以查看是否有漏添加的修改内容\
git diff -staged 查看暂存区与最近一次提交的差异，查看已暂存但尚未提交的修改\
git restore +文件 丢弃工作区中的修改，恢复文件在暂存区内的版本;没有暂存则恢复到最近一次提交的版本\
git restore --staged 取消暂存，将文件从暂存区内移出，保留工作区内的修改\
4.git分支\
实现不同功能在不同分支上独立开发\
git branch 查看分支 -v查看每个分支最后一次提交\
git branch uart 创建uart分支\
git switch uart 切换到uart分支 git checkout uart\
git switch -c uart 创建并切换到uart分支 git checkout -b uart\
git branch -d uart 删除已合并的分支\
合并分支：先切换到主分支 git switch main 再git merge uart （git merge后面的是需要合并的分支）\
即先切换到目标分支，再执行合并指令 同时如果发生合并冲突，需要手动解决冲突，再添加修改并提交 \
4.1 原理：分支在本质上是指向某一提交对象的可变指针，HEAD指针指向当前所在的分支,切换分支会切换工作目录，会把它恢复成最后一次提交的版本\
4.2 合并 git merge master 在合并冲突处理中，主要是通过git status来看哪里出现了问题，在通过文件修改或者mergetool(vimdiff)来解决冲突，git status来看是否解决\
4.3 分支管理 git branch --merged 已合并进当前分支的分支 --no-merged 尚未合并的分支 git branch -m old new 重命名分支\
4.4 分支开发工作流 长期分支：把经过充分测试的内容合并进更稳定的分支 主题分支：为单一功能/修复开分支,同时开多个互不干扰的试验分支\
4.5 远程分支 \
git fetch origin 拉取远程数据 git merge origin/master 合并到本地 git push origin serverfix 推送分支\
git push origin serverfix:serverfix 将本地分支推送到远程的同名分支\
跟踪分支:即远程分支有直接关系的本地分支 git checkout --track origin/serverfix 自动建议一个跟踪分支 \
git checkout serverfix 自动创建跟远程同名的跟踪分支 git checkout -b sf origin/serverfix sf跟踪serverfix git branch -vv 查看所有已设置的跟踪分支\
git branch -u origin/serverfix 设置本地分支跟踪刚拉取的远程分支或修改当前跟踪分支的上游分支\
4.6变基rebase \
定义为将一个分支上的所有修改移动到另一个分支上，前提为这两个分支来自于同一个祖先\
git checkout A | git rebase B （共同祖先为C) 在执行rebase时，会先找到祖先C，然后与当前分支A进行对比，将A相对于C的修改保存为临时文件，最后将当前分支指向B,该临时文件依序应用到目标基底分支B\
git checkout B | git merge A 此时所在版本即为合并版本\
git rebase --onto master server client client是从server中分离的分支，--onto表示取出client从server分支分歧之后的补丁直接应用到master指针(合并client到主分支，不合并server分支)\
然后想合并server分支了，执行git rebase master server 将server变基到master上\
rule:如果提交存在于你的仓库之外，别人可以基于你的提交进行开发，那么就不要执行变基\
变基本质为丢弃一些现有的提交，然后新建一些内容一样但实际上不同的提交\
用变基解决变基:git fetch | git rebase teamone/master\
5.远程仓库管理\
git remote -v 查看远程仓库\
git remote add origin 仓库地址\
git remote show <remote> 查看某个远程仓库\
git remote rename 原名 新名 给仓库改名 \
git remote rm 删除某个仓库 \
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
7.撤销操作\
:1.当你提交后发现忘记添加需要的文件时，可在第一次提交后重新添加即git add，而后运行git commit --amend,最终第二次提交代替了第一次提交\
:2.取消文件暂存状态 git reset HEAD <file> 将文件从暂存区移动到工作区\
:3.撤销对文件的修改 git checkout -- <file> (务必在弄清楚文件修改内容后在使用）\
8.打标签:人们使用这个功能来标记发布结点\
:1.git tag (搭配 -l) 列出已有的标签,可按特定的模式查询\
:2.标签分为轻量标签(仅仅为某个提交的引用)和附注标签:为存储在git仓库中一个完整的数据对象，而且还可以被校验。\
创建附注标签，加上-a选项:git tag -a v1.0 -m "my version v1.0" -m指定了一条存储在标签中的信息，若没写则系统会让你输入 \
 运行git show可以看到标签与之相对应的信息\
创建轻量标签:git tag +标签名 \
:3.后期打标签，即对过去已的提交打标签，需要在后面添加指定的校验和 \
:4.共享标签，将标签推送到共享服务器上 git push origin <tagname> 推送大量标签则使用--tags\
:5.删除本地标签,git tag -d <tagname> 删除远程标签,git push origin --delete <tagname>\
8.git别名\
git config --global alias.ci commit 也可以为某个较长的命令取别名“”\
9.GitHub\
学会git的基本操作，接下来实现将文件上传到GitHub仓库中：\
方式一：远端仓库存在且不为空，需要进行开发时 git clone最为推荐，若是只需要上传一两个文件，直接在GitHub上进行网页上传即可\
方式二:远端仓库为空，完整的项目首次上云时，选用init+remote add的形式，连接方式如已经有ssh密钥推荐使用ssh建立连接,同时需要新建与仓库相同的目录进行操作即可\
同时上传文件时，要看当前分支是否与GitHub上面的分支相一致\
10. git-filter-repo & git stash\
git filter-repo (--force) --path “文件路径" --invert-path 重写历史，即删去该文件的所有上传历史，同时不影响其他文件,注意上传以后需要重新与远程仓库建立链接\
git stash 将未提交的修改收起来，使工作区变得干净，适用于工作时遇到需要切换分支紧急修改保留当前工作进度 git stash pop 取回最近一份并在抽屉里删除\
git stash push -m "fafa" 带说明收起，方便辨认 git stash list 列出抽屉里所有收起 git stash apply/drop stash@{1} 取回/删掉特定的一份 git stash show -p 看最近一份修改了什么\
git config --global core.excludesfile ~/.gitignore_global 配置全局gitignore文件，不需要每个文件都配置，清单忽略文件需要自己配置 vim ~/.gitignore_global\
11.取消提交 :\
1.利用git log --oneline -num找出你所需要取消提交的哈希值\
2.git revert <哈希码> 生成反向提交\
3.push\
12.Git-协议\
1)服务器上的Git-协议:\
:1本地协议:即在项目合作中，通过共享文件系统搭建本地版本库(远程版本库则为同一主机上的另一目录),通过本地版本库进行clone，pull，fetch进行一系统操作，简单方便，但缺点是共享文件系统很难配置，传输速度较慢，每个人都有完整的shell权限，不可避免地可能会损坏版本库和文件\
:2.HTTP协议\
::1.智能HTTP协议：只需要运行在标准的HTTP/S端口就能使用各种的HTTP验证机制，通常只需要一个URL，省去为不同需求配置URL，可以提供只读版本库的服务，同时被广泛使用，或许是当下最流行使用git的方式\
缺点则为在须授权的推送管理凭证比SSH协议麻烦，同时架设HTTP协议的服务器比SSH的服务器棘手,除了这一点其他协议就没有它有优势了\
::2.dumbHTTP协议：\
:3.SSH协议\
大部分服务器都可以通过SSH协议访问，服务器也很容易架设，使用广泛普遍并且安全高效，但不支持匿名访问git仓库\
:4.Git协议\
类似于SSH协议，是包含在git里的守护进程，它始终在监听一个特定的端口(9418),访问无需授权.要让版本库支持 Git 协议，需要先创建一个 git-daemon-export-ok 文件,说明要么所有人都可以克隆这个仓库，要么所有人都不能，所以不能通过git协议进行推送,传输速度最快但缺少授权机制，把 Git 协议作为访问项目版本库的唯一手段是不可取的。 一般的做法里，会同时提供 SSH 或者 HTTPS 协议的访问服务，只让少数几个开发者有推送（写）权限，其他人通过 git:// 访问只有读权限。 Git 协议也许也是最难架设的。 它要求有自己的守护进程，这就要配置 xinetd、systemd 或者其他的程序，这些工作并不简单。 它还要求防火墙开放 9418 端口，但是企业防火墙一般不会开放这个非标准端口。 而大型的企业防火墙通常会封锁这个端口。\

