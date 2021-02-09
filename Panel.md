# 可视化操作面板
** 对于shell命令和稍微有点繁琐的步骤，你们可能在第一步部署环境和克隆项目的时候已经有点力不从心了。 **
** 不过不要紧，之后的所有操作都可以通过可视化的面板进行操作和编辑！！  👇 **
<a href="url"><img src="http://github.com/lan-tianxiang/jd_shell/blob/v3/.github/textbook/Panel1.png?raw=true" align="center" height="580" width="1000" ></a>

## 请按下面步骤开启该功能

- 进入主目录
    ```
    cd /home/myid/jd
    ```
- 拷贝面板配置文件
    ```
    cp sample/auth.json config/auth.json
    ```
- 开启！
    ```
    node panel/server.js
    ```
*注1：不同系统的包名不一定一样，需保证 node 大版本 >=10，安装好后使用`node -v`或`nodejs -v`命令可查看版本。*