## 控制面板获取 COOKIE 教程

#### 不会吧不会吧，不会有人看到按钮不会去试一下的吧
#### 好吧，我假设你是个乖孩子，不会在未看教程的情况下乱触发功能✅，那么 \
#### 输入登入账号密码后，点击扫描获取Cookie的按钮,打开手机京东扫码后，复制弹出的密钥 \
#### 接着直接填入config.sh的
#### cookie1="粘贴在这里"
#### 就可以啦，多账户以此类推
\
\
\
\
\
\
\
\
****

## 浏览器开发工具获取 Cookie 教程1（几乎遗弃）
### 1. 电脑Chrome系浏览器打开京东移动端官网[https://m.jd.com/](https://m.jd.com/)
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies1.png)
_注：建议使用无痕窗口，因为当需要切换账号时，一旦手动注销当前账号就会导致之前获得的cookie失效，该项目最多可以同时使用6个账号。_
### 2. 在浏览器中按F12进入开发者模式面板，然后点下图中的图标。
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies2.png)
_注：不同Chrome系浏览器操作类似，例如最新的Edge Chromium版。_
### 3. 此时是未登录状态，请使用手机短信验证码方式登录，如已登录请忽略此步骤。
_注：建议使用手机短信验证码登录，此方式cookie有效时长大概为31天，相较于其它登录方式时效最长。_
### 4. 登录后，选择开发者模式面板中的`Network`，有很多链接点击箭头`3`这里清空下。
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies3.png)
### 5. 然后回到左边的京东页面点击底部导航栏`我的`，这样出来的链接就变少了，如果没有就刷新网页多试几次。
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies4.png)
### 6. 在开发者模式面板中点击链接`log.gif`，右边滚动条向下滑找到`cookie:`，复制完整内容到本地，下面需要用到。
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies5.png)
### 7. 在开发者模式面板的`Console`中输入以下三行内容。
    var CV = '';
    var CookieValue = CV.match(/pt_key=.+?;/) + CV.match(/pt_pin=.+?;/);
    copy(CookieValue);
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies6.png) 
### 8. 将从第⑹步`Network`中复制出来的Cookie填入下面第一行的’单引号’内，如图，然后执行。
![](https://gitee.com/SuperManito/JD-FreeFuck/raw/main/icon/GetCookies7.png)
### 9. 成功回车执行后，我们想要的内容就会在你的系统剪贴板上，然后右键粘贴或`Ctrl + V`至本地，下面需要用到。
_注：内容格式为”pt_key=xxxxxxx;pt_pin=xxxxx;”，有如下俩种情况，不排除其它可能性，京东账号注册方式不同呈现的内容也不同，每个账号都不一样，内容是否正确需通过脚本进行验证，以下内容仅供参考。_

    pt_key=AAakjshdsaZHQOd_SiYLYi8shkjsahkdjsahdskjahdsakho;pt_pin=jd_6a596373acc;
    pt_key=Aadq7wmHADCwQ831254235VA5J7mh3_b-czTdFNIyXtRN1WasfewqqawZItEp1dQhjgfnrmrc;pt_pin=%E7%AB%A2%E9%AB%A1%E5%13%78;

***
