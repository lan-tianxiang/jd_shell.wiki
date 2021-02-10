## 如何看到我的助力码呢？
Linux和安卓如下：
```
    cd /home/myid/jd   #进入主目录
    bash export_sharecodes.sh   #运行输出
```
docker如下：
```
    cd /root   #进入主目录
    bash export_sharecodes.sh   #运行输出
```

* _原理是读取运行后日记中的参数获取到的，所以先前或最少运行一次后才能的取出来_
* _多账户并发的用户请对照export_sharecodes.sh.all的格式自我修改以及重命名_