# Area
* git clone git@xxx/client.git --progress 操作中刷新状态
#Current
* git reset --hard origin/release 将远端release强制覆盖本地release
* git reset --hard HEAD 将本地release重置成本地最新分支
* git reset --hard develope 将本地release重置成本地develope分支
* git reset --hard commitId 回滚到指定commitId版本
* git reset 撤销add操作
# State
* git log --no-merges --after="00:00:00 2017-4-28" 根据时间查询
* git log --pretty=oneline --author="hexin" --since="2018-4-15" 根据作者和时间查询
* git log --graph --author="chisongqi" --stat 根据作者查询
* git remote show origin 查看remote地址，远程分支，还有本地分支与之相对应关系等信息
* git remote prune origin 查看远程仓库已经不存在的分支
# Common
* git branch -D branch_name 删除本地分支<branch_name>
* git branch -a 查看所有本地分支和远程分支
* git branch -r 只查看远程分支
* git branch --set-upstream release_rights origin/release_rights 关联远程分支<release_rights>
* git checkout --ours xxx/A.java // 抛弃甲的版本，保留乙的
* git checkout --theirs xxx/A.java // 抛弃乙的版本，完全采用甲的
* git checkout ver.1.32 迁出指定tag版本
* git checkout dev A.class 从dev分支merge文件A.class到当前分支
* git tag -a ver.7.29.2 -m "ver.7.29.2" 添加tag
# Coloaborate
* git pull -f origin release 将本地release强制覆盖远端release
* git push --tags 提交tag
* git push -f origin master 强行提交到远程仓库<master>
* git push -u origin master 如果当前分支与多个主机存在追踪关系，则可以使用 -u 参数指定一个默认主机，这样后面就可以不加任何参数使用git push



