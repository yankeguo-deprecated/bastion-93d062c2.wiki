语言：[\[EN\]](Sandbox-EN) [CN]

【WIP】

Bastion 为每个用户提供了一个基于 Docker 的沙箱环境，用户在使用 SSH 登入 Bastion 时，Bastion 的 SSHD 进程会无缝将用户的 SSH 连接切换进入沙箱环境。用户也可以使用 SCP 等任何基于 SSH 的工具操作沙箱环境。

在沙箱内，每个用户都具有 root 权限，可以进行任何 Linux 操作。