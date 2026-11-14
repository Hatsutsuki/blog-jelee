## Serv00 部署 AList

实现真正的访问即保活，访问即唤醒。
实现重启进程自动更新最新版的Alist，运行 AList

---

### 部署 Alist 前的一些准备工作

**参考[使用Serv00免费虚拟主机部署Alist]([查看链接](https://zhuanlan.zhihu.com/p/680607217))**

1. 注册账号
2. 允许Run your own applications
3. 添加两个TCP端口
4. 新建一个数据库

**接着回到Panel中，找到WWW Websites选项卡**

使用Add website功能新建一个Node.js类型的网站
可删除原来的 xxx.serv00.net 并重新使用 xxx.serv00.net

![1](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/1.jpg?sign=NfbOpPdpcf5qyTy4j7bTdxiwMVIW3weBRjkcdOIHT04=:0)

最后点击下方的 Add 按钮进行生成。

**自定义域名**

(使用xxx.serv00.net二级域名可跳过该步骤)
在 Panel 中点击左侧菜单栏中的 SSL ，然后点击上方菜单栏中的 WWW websites ，复制第一个 IP Address ，并在网站管理处添加 A 记录。

![2](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/2.jpg?sign=T0rwpyT3AepNzAi-Jh2nJNM5Ad7l7JvEGoaeenDrv5c=:0)

**生成一个 Let's Encrypt 证书：**

在 Panel 中点击左侧菜单栏中的 SSL ，然后点击上方菜单栏中的 WWW websites ，点击第一个 IP Address 最右侧的 Manage 按钮，再点击上方菜单栏中的 Add certificate 按钮，Type 选择 Generate Let's Encrypt certificate， Domain任选一个即可，最后点击下方的 Add 按钮进行生成。

![3](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/3.jpg?sign=3qMNedHPNhdm_ISLV1zUmk022Vu0iq0giV0_z2SeuMo=:0)

![4](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/4.jpg?sign=76bjiwPr8_4tvuPlg53RdFDmC3eoO6M-7nssAr82Uug=:0)

---

### 部署Alist

**接着使用SSH登入到你的账户，我使用的SSH客户端是[Termius]([查看链接](https://termius.com/))**

![5](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/5.jpeg?sign=VvLQVPkXWHezAyJ4Z2dutp5jMin2_rp4MVdQLLz-7Pk=:0)

**进入 nodejs 的工作目录：**

cd ~/domains/网站/public_nodejs

记得把网站替换成你的网站

**下载AList和运行Node.js的基础文件：**

bash <(curl -s https://raw.githubusercontent.com/jinnan11/serv00-api/main/install_alist.sh)

![6](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/6.jpeg?sign=ULdc8oL2eG_3btAxpLJaZcRxN2eNHRN1X_xp5k1xLsI=:0)

**根据提示修改相关端口号**

右键点击文件，选择View/Edit > Source Editor，进行编辑
首次使用需要在Choose another editor添加Source Editor

![7](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/7.jpeg?sign=iQVOjE2QQKSk4qnen5iNlvwUD_xi-QhDcBUxJcwPMno=:0)

1. app.js 第13行端口号需要和data/config.json中的第26行的端口号保持一致![app.js](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/8.jpeg?sign=HYHweSrdVJHmFZBnpQ7fiPmTONuKQ29MQHJoiGnjXiM=:0)

2. 修改data/config.json

   参考[使用Serv00免费虚拟主机部署Alist]([查看链接](https://zhuanlan.zhihu.com/p/680607217))

   补充
   第25行的IP地址无需修改，使用默认0.0.0.0
   第26行的端口号需要和app.js中的第13行端口号保持一致
   第83行的端口号5246改为0![data/config.json](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/9.jpeg?sign=2DeviWo576h2tKGP51ojDa_3rkXAT0Ri9CO5uwVx-Nw=:0)

**启动一次AList，查看运行是否正常**

./web.js server

运行正常，记得把管理员用户的密码记住。接着使用Ctrl+c停止运行。

![10](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/10.jpeg?sign=klIbjt9BysbEjuEqNF6-FvlolvCPTJ34w3utB_hj_jc=:0)

**安装npm22:**

npm22 install

![11](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/11.jpeg?sign=swgaf_4k5sPOgAwV0URJx36IYWPxUb1KIRdfSrPqsj4=:0)

访问您的网站

![12](https://eru.icu:23333/d/Ecloud_I/Picture/BlogImages/12.jpeg?sign=LTxWJSntVrZnDZvAHh9ZsEYvElYdKF3wAKhKCnSc_1Y=:0)

---

### 自动启动

你可以通过访问网站对项目进行唤醒，如果你需要保活，可以使用以下公共服务对网页进行监控：

1. [cron-job.org]([查看链接](https://console.cron-job.org/))
2. [UptimeRobot]([查看链接](https://uptimerobot.com/))

同时，你也可以选择自建 [Uptime-Kuma]([查看链接](https://github.com/louislam/uptime-kuma)) 等服务进行监控。

---

### 常见问题

1. **如何更新AList**

SSH 登录 Serv00，输入以下命令：

killall -u $(whoami)

访问网站

2. **国内为什么访问不了网站**

Serv00部分服务器不定期屏蔽国内IP。
套一层CF 或 使用代理工具，访问网站

3. **为什么挂载不了国内网盘**

Serv00部分服务器不定期屏蔽国内IP。

看邮件 SSH/SFTP server address

s7.serv00.com = S7
s8.serv00.com = S8

请自行访问测试站查看支持情况：
测试站：[查看链接](https://test.jnpan.top/)

### 本教程常见指令

#### 随机生成一个AList密码
./web.js admin random
(需要在~/domains/网站/public_nodejs路经下运行)

#### 关闭用户所有进程
killall -u $(whoami)

---

### 相关参考网站

使用Serv00免费虚拟主机部署Alist：[查看链接](https://zhuanlan.zhihu.com/p/680607217)

Serv00 进程保活最终解决方案：[查看链接](https://saika.us.kg/2024/08/15/serv00-keep-alive)

自动构建 alist （FreeBSD 版本）：[查看链接](https://github.com/jinnan11/alist-freebsd)