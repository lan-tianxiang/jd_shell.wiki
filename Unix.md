## 安装流程

### 1. 安装环境(依赖)



- **OpenWrt**， **需要添加官方软件源，** 如果某个软件包已集成在固件中，则可跳过安装。如果你会编译，可以把下面这些包直接编译在固件中。
    ```
    opkg update && opkg install git git-http wget curl node node-npm perl diffutils
    ```
    **声明：OpenWrt环境千差万别，不保证一定可用，需要根据自己的环境来配置，如果OpenWrt安装了docker，也可以使用docker的方法。**

*注1：不同系统的包名不一定一样，需保证 node 大版本 >=10，安装好后使用`node -v`或`nodejs -v`命令可查看版本。*

***

- **MacOs**

1. 在[Node.js官网](https://nodejs.org/zh-cn/download)下载并安装Node.js长期支持版（已包括npm）；

2. 安装git、wget、curl、perl，可能某个软件已经集成在系统中。

 \
 \
.

### 2.输入一键安装脚本
```
wget -q https://gitee.com/highdimen/jd_shell/raw/v3/install_scripts/linux_install_jd.sh -O linux_install_jd.sh && chmod +x linux_install_jd.sh && bash linux_install_jd.sh
```
<img width="600px" src="https://user-images.githubusercontent.com/42911023/112751658-aacf2000-9001-11eb-8d46-55170e90b6e1.png" alt="GitHub Readme Stats" />


选择选项4，开始安装即可！！！


- 如有帮助到你，请点亮 star 。