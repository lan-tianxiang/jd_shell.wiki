# 申明

1. **如果被手机杀掉了进程，那么所有定时任务都不会执行了。**

2. **绝大部分手机在一段时间不使用以后，将进行低功耗状态，这个状态下，所有程序都将受限，那么自然定时任务也就不会运行了。这种情况在晚上睡觉时尤其明显。**

## 更新说明

- 2021-3-28 根据更新的架构，再次重写教程，小白级教程！！！！

- 2021-2-18 已经重写安卓Termux的教程部分并做了更新，90%以上的正常安卓手机都能够运行（配置达到Termux的安装要求即可）


***
## 安装流程

1. 搜索并安装 `Termux`(百度或者酷安上搜索下载)。

2. 安装依赖

- 2.1切换国内安装源
```
termux-change-repo #在图形界面引导下,直接触摸选择Tsinghua（清华源）
```
- 2.2输入一键安装脚本
```
wget -q https://gitee.com/highdimen/jd_shell/raw/v3/install_scripts/linux_install_jd.sh -O linux_install_jd.sh && chmod +x linux_install_jd.sh && bash linux_install_jd.sh
```
选择选项3，开始安装即可！！！

针对`Termux`输入麻烦，多多使用`Tab`键自动补全是个好习惯。`termux-ohmyzsh`也是一个神器，启用后可以帮助输入。
***
## 切记事项（必看！！）
    ```
    crond -ipP
    ```
    **请注意：每次重启手机或重启`Termux`后需要重新输入上述命令。**

    如果输入上述命令后显示类似以下内容的错误，那么表示cronie已经启动好了，无需再次启动：
    ```
    crond: can't lock /data/data/com.termux/files/usr/var/run/crond.pid, otherpid may be 3087: Try again
    ```


- 如有帮助到你，请点亮 star 。