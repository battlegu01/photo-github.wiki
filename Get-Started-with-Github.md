# 在Github上创建仓库并提交的基本操作指南
## 添加ssh key进行身份验证
* 1.本地命令行（windows下通过Git Bash命令行执行）执行命令
```
ssh-keygen -t rsa -C "******@***.com"//填写注册时的邮箱账号
```
* 在用户目录下.ssh文件夹中找到id_rsa.pub文件，复制文件中全部内容
* 在github个人头像下找到Settings选项,选在SSH And GPG Keys并Add SSH Key
![](https://github.com/battlegu01/photo-github/raw/master/add-ssh-key.png)
* 将复制的id_rsa.pub中的内容粘贴进去，即实现了免密访问github

## 已有本地仓库
## pull远程Github仓库

