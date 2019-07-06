# 从网页获取
如果你是服主, 打开 https://login2.nide8.com:233/server/intro

在下面配置服务端应该可以看到这些

> 1. 配置服务端
> 命令行  麦块科技  MCSMANAGER
> - [下载登录组件](javascript:) 改名为nide8auth.jar，并保存到服务端根目录
> - 在原有的命令行上添加以下红色部分参数，其他不要更改，以下只是范例:
> 
>   java `-javaagent:nide8auth.jar=1fa9875e9............25400b59b6a` -Xmx1024M -Xms1024M -jar minecraft_server.jar nogui
> - BC群组服需要添加参数至所有服务端，包括BC端和子服
> - 在server.properties中将online-mode设置为true，如果是BC群组服，只需要设置BC端，子服应设置false

通行证服务器id就在这里

`-javaagent:nide8auth.jar=` 后面的那一串的 `1fa9875e9............25400b59b6a` 就是服务器id

# 从注册链接获取
> 3. 玩家注册链接
> 
> https://login2.nide8.com:233/`1fa9875e9............25400b59b6a`/loginreg
>
emm..不用多说了吧.

# 从加入的服务器获取
打开 https://login2.nide8.com:233/account/index 点击需要获取的 服务器的ID 的服务器详情

复制 URL 到文本编辑软件里 (如 notepad - 记事本)

https://login2.nide8.com:233/`1fa9875e9............25400b59b6a`/server