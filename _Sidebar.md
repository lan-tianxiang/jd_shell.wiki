
总览
  说明
    [[关于|Linux系统]]
    [[安卓|Android]]
## 更新日志

- 2020-11-15：为保持跨平台兼容性，把`Docker`的`shell`也更换为`bash`，Docker用户需要删除原来的镜像重新部署方可正常使用。
    ```
    docker stop jd                # 停止名为jd的容器
    docker rm jd                  # 删除名为jd的容器
    docker rmi evinedeng/jd-base  # 删除名为evinedeng/jd-base的镜像
    ```
    无需重新配置，直接按原来的`docker run`命令重新部署即可恢复原有内容。
<details>
  <summary>这里是下拉</summary>
  
  这里是下拉内显示的内容，记得先空一行
</details>