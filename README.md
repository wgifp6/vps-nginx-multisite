# 搬瓦工绑两个域名教程：一台 VPS 同时跑两个网站，从 DNS 解析到 Nginx 虚拟主机全流程讲透——新手照着做不踩坑，附搬瓦工套餐对比与购买入口

朋友前几天问我，他在搬瓦工买了一台 CN2 GIA-E 的 VPS，想同时跑两个站，但不知道怎么把两个域名分别绑上去。我跟他说：这事不难，Nginx 做虚拟主机，一台机器绑几十个域名都不是问题——难的是第一次配，容易在 DNS 解析和 Nginx 配置文件上卡住。

这篇文章就把**搬瓦工绑两个域名**这件事从头到尾捋一遍，DNS 到 Nginx 配置，一步一步走完。只要跟着做，应该不会出问题。

---

## 搬瓦工 VPS 绑域名是什么意思？

先说清楚概念，避免绕弯。

**绑域名**，本质上是两件事同时做：第一，在域名注册商那里把域名的 A 记录指向你的 VPS IP 地址；第二，在 VPS 上的 Web 服务器（通常是 Nginx）里告诉它：收到这个域名的请求，应该返回哪个网站的文件。

一台搬瓦工 VPS 只有一个公网 IP。绑两个域名，就是让两个域名同时解析到这一个 IP，然后 Nginx 根据请求头里带的域名信息，判断应该返回哪个站点的内容。这个机制叫**基于域名的虚拟主机**（Name-based Virtual Host）。

明白这个逻辑，后面的操作就全能理解了。

---

## 第一步：确认你的搬瓦工 VPS 公网 IP

登录搬瓦工的 KiwiVM 后台管理面板，在首页就能看到你的 VPS IP 地址（Main IP）。记下来，后面 DNS 配置会用到。

如果你记不清 KiwiVM 怎么进，步骤是这样的：

1. 登录搬瓦工官网账户
2. 进入「Services」→「My Services」
3. 点击你的 VPS 套餐，找到「KiwiVM Control Panel」入口
4. 点击进入，首页就有 IP 信息

顺便确认一下你的 VPS 有没有正常运行（Status 显示 Running）。没跑起来的话，先点 Start。

---

## 第二步：给两个域名分别做 DNS 解析

两个域名都需要做同一件事——把 A 记录指向你的 VPS IP。

以常见的域名解析界面为例，每个域名各添加两条 A 记录：

| 主机记录 | 记录类型 | 记录值（你的 VPS IP） | TTL |
|------|------|------|------|
| `@` | A | `你的VPS公网IP` | 600 |
| `www` | A | `你的VPS公网IP` | 600 |

`@` 代表裸域名（比如 `example.com`），`www` 代表带 www 的访问（`www.example.com`）。两条都加，两种方式都能访问到。

两个域名都按这个来。完成后，DNS 生效一般需要几分钟到一小时，有时候快，有时候慢，耐心等一下。

可以用 `ping 你的域名` 命令来确认是否生效，如果 ping 回来的 IP 是你的 VPS IP，说明解析成功了。

---

## 第三步：SSH 登录搬瓦工 VPS

DNS 解析在等待的时候，可以先把 VPS 这边搞定。

用 SSH 连接 VPS，命令格式是：

bash
ssh root@你的VPS IP -p 你的端口号


端口号在 KiwiVM 面板里能找到（SSH Port 那一项），不是默认的 22，搬瓦工会分配一个随机端口。

连上之后，确认 Nginx 有没有装。输入：

bash
nginx -v


如果返回版本号，说明已经装好了。如果提示 `command not found`，先装 Nginx：

Ubuntu / Debian 系统：

bash
apt update && apt install nginx -y


CentOS / Rocky Linux 系统：

bash
yum install nginx -y
systemctl start nginx
systemctl enable nginx


装好后访问你的 VPS IP（在浏览器直接输入 IP），能看到 Nginx 默认页面就算成功。

---

## 第四步：为两个网站分别创建目录和测试页面

搬瓦工绑两个域名，意味着你要跑两个独立的网站。每个网站有自己的文件目录。

先建好目录结构：

bash
mkdir -p /var/www/site1
mkdir -p /var/www/site2


然后各写一个简单的测试页面，等配置好之后用来验证是否生效：

bash
echo "<h1>这是网站1 - domain1.com</h1>" > /var/www/site1/index.html
echo "<h1>这是网站2 - domain2.com</h1>" > /var/www/site2/index.html


把 `domain1.com` 和 `domain2.com` 换成你的实际域名，方便后面辨认。

---

## 第五步：配置 Nginx 虚拟主机——核心步骤

这一步是整个教程的重点，也是最容易出错的地方。

Nginx 通过**不同的 server 配置块**来区分不同域名对应的网站。每个域名写一个 server 块，`server_name` 填对应的域名，`root` 指向对应的网站目录。

### 方法一：每个域名一个配置文件（推荐）

这种方式管理起来更清晰，网站多了也不乱。

**第一个域名的配置文件：**

bash
nano /etc/nginx/conf.d/site1.conf


写入以下内容（把 `domain1.com` 替换成你的第一个域名）：

nginx
server {
    listen 80;
    server_name domain1.com www.domain1.com;
    root /var/www/site1;
    index index.html index.php;

    location / {
        try_files $uri $uri/ =404;
    }
}


**第二个域名的配置文件：**

bash
nano /etc/nginx/conf.d/site2.conf


写入：

nginx
server {
    listen 80;
    server_name domain2.com www.domain2.com;
    root /var/www/site2;
    index index.html index.php;

    location / {
        try_files $uri $uri/ =404;
    }
}


保存退出（`Ctrl+X` → `Y` → `Enter`）。

### 方法二：写在同一个文件里（两个域名数量少时也可以）

如果你只是临时测试，或者不在乎分文件管理，直接在一个 conf 文件里写两个 server 块也行：

nginx
server {
    listen 80;
    server_name domain1.com www.domain1.com;
    root /var/www/site1;
    index index.html;
}

server {
    listen 80;
    server_name domain2.com www.domain2.com;
    root /var/www/site2;
    index index.html;
}


两种写法效果一样，区别只是文件组织方式不同。

---

## 第六步：检查配置并重载 Nginx

配置文件写完之后，先检查语法有没有问题：

bash
nginx -t


正常输出是这样的：


nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful


如果有报错，说明配置文件某处写错了。常见问题：漏了分号、括号没闭合、域名拼错了。仔细对照上面的示例再检查一遍。

检查通过后，重载 Nginx 使配置生效：

bash
nginx -s reload


不用重启，reload 就够了，不会中断已有连接。

---

## 第七步：验证两个域名是否正常工作

配置完成后，在浏览器分别访问两个域名：

- 访问 `http://domain1.com`，应该看到「这是网站1」
- 访问 `http://domain2.com`，应该看到「这是网站2」

如果两个域名返回的内容不一样，说明虚拟主机配置成功了。

---

## 常见问题处理

**问题一：两个域名都显示同一个网站内容**

很可能是 DNS 解析还没生效，或者 `server_name` 没填对。先确认 ping 两个域名返回的 IP 是否正确，再检查 `server_name` 里的域名是否和实际域名完全一致（大小写、有无 www 都要对）。

**问题二：访问显示 Nginx 默认页面而不是自己的页面**

说明请求没有匹配到对应的 server 块，被 Nginx 默认配置接管了。检查配置文件放的位置是否正确（应该在 `/etc/nginx/conf.d/` 目录下），以及 `nginx -t` 是否通过。

**问题三：403 Forbidden 错误**

通常是网站目录权限问题。运行：

bash
chmod -R 755 /var/www/site1
chmod -R 755 /var/www/site2


---

## 进阶：给两个域名都配上 HTTPS

现在不配 HTTPS 说不过去。用 Certbot 申请免费的 Let's Encrypt 证书，两个域名各申请一次。

先安装 Certbot：

Ubuntu / Debian：
bash
apt install certbot python3-certbot-nginx -y


然后给第一个域名申请证书（Certbot 会自动修改 Nginx 配置加入 SSL）：

bash
certbot --nginx -d domain1.com -d www.domain1.com


同样给第二个：

bash
certbot --nginx -d domain2.com -d www.domain2.com


按提示填入邮箱，同意条款，完成后两个域名都自动切换到 HTTPS，浏览器地址栏会显示锁头。

证书有效期 90 天，Certbot 安装后会自动创建续期任务，不需要手动管理。

---

## 搬瓦工在售套餐对比

说到搬瓦工绑域名建站，顺带整理一下目前在售的主要套餐，方便还没购买或者想换套餐的朋友参考。

| 套餐系列 | 内存 | SSD | 月流量 | 带宽 | 线路 | 价格 | 购买 |
|------|------|------|------|------|------|------|------|
| KVM 入门版 | 1 GB | 20 GB | 1 TB | 1 Gbps | 普通线路，可迁 CN2 | $49.99/年 |  [立即购买](https://bit.ly/BanWaGon) |
| KVM 标准版 | 2 GB | 40 GB | 2 TB | 1 Gbps | 普通线路，可迁 CN2 | $99.99/年 |  [立即购买](https://bit.ly/BanWaGon) |
| CN2 GIA-E 1G | 1 GB | 20 GB | 1 TB | 2.5 Gbps | DC6 CN2 GIA-E + 14机房可迁 | $169.99/年 |  [查看此套餐](https://bit.ly/BanWaGon) |
| CN2 GIA-E 2G | 2 GB | 40 GB | 2 TB | 2.5 Gbps | DC6 CN2 GIA-E + 14机房可迁 | $299.99/年 |  [查看此套餐](https://bit.ly/BanWaGon) |
| 香港 CN2 GIA（A款） | — | SSD | 500 GB | 高速 | 三网 CN2 GIA，香港直连 | $89.99/月 |  [查看此套餐](https://bit.ly/BanWaGon) |
| 香港 CN2 GIA（B款） | — | SSD | 1 TB | 高速 | 三网 CN2 GIA，香港直连 | $155.99/月 |  [查看此套餐](https://bit.ly/BanWaGon) |

**怎么选：**

- 个人博客、小型项目：KVM 入门版够用，$49.99 一年，相当于每个月不到 30 块人民币
- 两个网站都需要稳定的国内访问速度：上 CN2 GIA-E，这个线路电信联通走 CN2 GIA，移动走 CMIN2，晚高峰也不会太惨
- 广东方向业务、低延迟要求高的：香港 CN2 GIA 是最顶的线路，广东延迟能低到 9ms 左右，就是价格不便宜

搬瓦工还会不定期上架限量版套餐，同等配置比常规套餐便宜一多半。有货就直接上，犹豫一会儿就没了。

👉 [查看搬瓦工当前所有在售套餐](https://bit.ly/BanWaGon)

---

## 常见问题 FAQ

**Q：搬瓦工一台 VPS 最多能绑几个域名？**

A：理论上没有硬性上限。Nginx 可以同时处理几十个甚至上百个虚拟主机，实际限制是你的 VPS 内存和 CPU 够不够撑起那么多网站的并发请求。入门配置跑两三个轻量网站完全没问题。

**Q：两个域名绑在同一个 VPS，会互相影响吗？**

A：不会。Nginx 的虚拟主机是隔离的——一个站崩了，另一个照样跑。但如果 VPS 本身资源耗尽（内存不够、CPU 跑满），两个站都会受影响，这是硬件层面的共享，不是 Nginx 层面的问题。

**Q：DNS 解析填了但访问还是失败，怎么办？**

A：先等一会儿，DNS 生效有延迟。等不了的话用 `dig 你的域名 @8.8.8.8` 命令查询，看 Google 的 DNS 有没有拿到你的 VPS IP。如果拿到了但还是访问不了，问题一般在 Nginx 配置或者 VPS 防火墙上。

**Q：两个网站能不能用同一个 SSL 证书？**

A：两个不同的顶级域名要分别申请证书，不能共用。Let's Encrypt 支持多域名证书（SAN），但前提是这些域名在同一个申请命令里。两个独立域名还是建议各申请一次，管理更清晰。

**Q：搬瓦工的 VPS 支持 IPv6 吗？**

A：目前部分机房支持，比如洛杉矶 DC99、弗里蒙特、圣何塞等机房已经开放 IPv6 地址申请，在 KiwiVM 后台可以启用。绑域名的话，IPv6 的操作和 IPv4 一样，DNS 改成 AAAA 记录就行。

---

## 一句话总结

搬瓦工绑两个域名，核心就两步：DNS 各加 A 记录指向同一个 VPS IP，Nginx 各写一个 server 块区分两个域名。操作量不大，主要是第一次配不熟，跟着上面步骤走一遍就清楚了。

如果还没有搬瓦工 VPS，或者现在的套餐想升级一下，可以先看看当前有哪些在售方案——

👉 [前往搬瓦工查看最新套餐与价格](https://bit.ly/BanWaGon)

新账户购买后 30 天内不满意可以全额退款，直接在后台发工单申请，自动处理。拿来试两周，跑跑看速度，觉得合适再长期用，风险不大。
