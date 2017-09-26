语言：[\[EN\]](Agent-EN) [CN]

本文描述如何配置 Bastion Agent

Bastion Agent 是运行在受管服务器上的命令，负责获取 Bastion 的权限信息，创建/修改/禁用 对应的本地账户。一般情况下，使用 crontab 保持每分钟运行一次，进行同步。

## 前置条件

Bastion Agent 可以运行在各种 Linux 系统上，只需要满足以下条件。

* `/bin/bash` 用于执行脚本
* `/etc/sudoers.d/` Agent 会将具有 sudo 权限的用户写入 `/etc/sudoers.d/bastion-sudoers` 文件 （一般情况下，只要安装有 `sudo`，就会有该文件夹）
* `usermod`, `useradd` 用于 创建/修改/禁用 对应的本地账户
* `sshd` SSH 服务

## 在管理界面添加受管服务器

在管理界面添加受管服务器，随后在右侧列表，点击 `详情`，查看对应的 `token` 

## 安装 Agent

1. 下载可执行文件 `blackbox`

前往 https://github.com/go-ireul/bastion/releases 下载 `blackbox-vXXXXXX-linux-amd64.zip` 文件，解压得到可执行文件 `blackbox`

2. 将可执行文件放置在常见位置，比如 `/usr/local/bin`

3. 创建配置文件 `/etc/blackbox.yaml`

```yaml
token: xxxxxxxxxxxxxx
host: https://ebs.example.com
```
`token` 受管服务器的 `token`，可以在管理界面，点击服务器 `详情` 查看

`host` Bastion 服务器地址，包含 `http://` 前缀，尾部**不能**有 `/`

4. 配置 crontab

在 `root` 用户下，使用 `crontab -e` 命令，创建 `crontab`

增加如下一行记录即可完成配置

```crontab
* * * * * /usr/local/bin/blackbox
```
