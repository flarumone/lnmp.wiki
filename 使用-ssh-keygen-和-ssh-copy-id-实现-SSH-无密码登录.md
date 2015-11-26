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