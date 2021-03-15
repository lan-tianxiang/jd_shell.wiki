# 可视化操作面板
### 对于shell命令和稍微有点繁琐的步骤，你们可能在第一步部署环境和克隆项目的时候已经有点力不从心了。
### 不过不要紧，之后的所有操作都可以通过可视化的面板进行操作和编辑！！  👇
<a href="url"><img src="http://github.com/lan-tianxiang/jd_shell/blob/v3/.github/textbook/Panel1.png?raw=true" align="center" height="580" width="1000" ></a>

## 请按下面步骤开启该功能

- 进入主目录
    ```
    cd /home/myid/jd  #这是linux
    cd ~/jd/    #termux
    ```
- 拷贝面板配置文件
    ```
    cp sample/auth.json config/auth.json
    ```
- 开启！
    ```
    node panel/server.js
    ```
- 进入编辑
    打开浏览器 127.0.0.1:5678

## 现在支持一键开启啦
    ```
    bash jd.sh panelinit
    ```
即可打开，若手机电脑连接同一网络，还可在电脑上输入手机的IP:5687来访问！！！  轻松获取cookie,设定定时任务，查看日记等等等！！！！！！！！

*注1：默认初始账号为admin密码为adminadmin*