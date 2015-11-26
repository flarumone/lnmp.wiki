**0x00 开始**  
ssh-keygen 产生公钥与私钥对
ssh-copy-id 将本机的公钥复制到远程机器的 ~/.ssh/authorized_keys 文件中，实现和服务器建立信任

**0x01 添加 ssh 公钥认证**  
```
ssh-keygen -t rsa -C "email@example.com"
```
已有 ssh 密钥可忽略，公钥默认保存于 `~/.ssh/id_rsa.pub`

**0x02 添加公钥到服务器**  
```
ssh-copy-id -i ~/.ssh/id_rsa.pub username@serverip
```

**0x03 如果端口不是22，按如下方式**  
```
ssh-copy-id -i ~/.ssh/id_rsa.pub "-p 998 username@serverip"
```

**0x04 验证与修复** 
添加成功后重新连接，检查是否已经使用公钥认证（只要不再提示输入密码就可以登陆，那就表示公钥验证成功）。
如果更新了个人的ssh密钥对，导致ssh认证失败：`Agent admitted failure to sign using the key` 重新注册一下自己的私钥即可解决：
```
ssh-add ~/.ssh/id_rsa
```

**0x05 禁用root登录及密码验证** 
在修改服务器sshd配置前，需要确保使用个人密钥可以成功登录（不然当我们禁用密码登录，密钥登录又失败时，会死得很惨的……）
```
vi /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
```