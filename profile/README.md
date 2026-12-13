# 搬瓦工教程：搬瓦工怎么用？从购买、SSH登录到搭建网站，新手照着做

**这份搬瓦工教程按新手实际要做的顺序写，五步做完，从登录到网站能打开大约 10 分钟。** 五步是：选套餐付款（支付宝能付）、在 KiwiVM 面板拿到 IP、端口和 root 密码、SSH 登录、跑一遍体检、装 nginx 把网站放上去。命令都在测试机上跑过，贴的是真实输出。还没买的，价格优先选 [40G KVM PROMO](https://www.bwg-cn88.com/24.html?f=gh-tut)（$52.99/半年），练手够用。

**目录**：[**第一步：选套餐、付款**](#第一步选套餐付款) · [第二步：打开面板](#第二步打开-kiwivm-面板) · [第三步：SSH 登录](#第三步ssh-登录) · [第四步：跑体检](#第四步跑一遍体检搬瓦工使用教程配的脚本) · [第五步：搭建网站](#第五步搬瓦工搭建网站三条命令装好-nginx) · [接下来学什么](#接下来学什么) · [常见问题](#常见问题)

搬瓦工怎么用：买的是一台在国外机房的 Linux 服务器，用 SSH 远程登录上去敲命令。从付款到网站能打开，就是下面五步，每一步对应下面一个小节。

<img src="images/five-steps.svg" alt="搬瓦工新手五步：选套餐付款，打开 KiwiVM 面板，SSH 登录，跑体检，装 nginx 建站" width="100%">

*图：新手五步。*

## 第一步：选套餐、付款

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换。** 价格优先选 40G KVM PROMO（年付 $99.99）；配置优先选 80G KVM PROMO（4 GB 内存，月付 $19.99）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">80G KVM PROMO</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$19.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">4 GB 内存 · 80 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">普通线路 · 3 TB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">月付 $19.99，不续即停</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-tut">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-tut">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/25.html?f=gh-tut">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。买小了不用重买，后台能自己升级，只补差价。要更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-tut)。

选好以后，付款三步：

1. 点“查看购买页”，选付款周期；有的套餐还能选机房。
2. 点 Add to Cart，再点 Checkout，填邮箱和账单信息注册账户。
3. 付款方式选支付宝、银联、PayPal 或信用卡。

## 第二步：打开 KiwiVM 面板

**登录要用的 IP、SSH 端口和 root 密码，都在 KiwiVM 面板里。** 付款后进客户区的 Services，点服务器右侧的齿轮，再点 Open KiwiVM。KiwiVM 是每台服务器自带的管理网页：

<table>
<thead>
<tr><th width="96" align="center">要找的</th><th width="287" align="left">在 KiwiVM 的哪里</th><th width="580" align="left">说明</th></tr>
</thead>
<tbody>
<tr><td align="center">IP</td><td align="left">主页面的 Public IP address</td><td align="left">服务器的地址</td></tr>
<tr><td align="center">端口</td><td align="left">主页面的 SSH Port</td><td align="left">不一定是 22，以这里显示的为准</td></tr>
<tr><td align="center">root 密码</td><td align="left">左侧 Root password reset</td><td align="left">点 Generate & Set New Root Password，页面显示新密码</td></tr>
</tbody>
</table>

> [!WARNING]
> 新密码只显示这一次，马上复制保存。生成以后旧密码立即失效。

## 第三步：SSH 登录

**Windows 10/11 和 macOS 都自带 SSH，一行命令就能登录。** Windows 打开 PowerShell，macOS 打开“终端”，输入下面这行，把 IP 和端口换成你的：

```bash
ssh root@你的IP -p 端口
```

第一次连接会问要不要继续，输入 `yes` 回车；再粘贴密码回车。输密码时屏幕上不显示字符，是正常的。看到 `[root@主机名 ~]#` 就是登录成功了。带截图的步骤见 [搬瓦工首次登录教程](https://www.bwhguide.com/tutorials/first-login/)。

## 第四步：跑一遍体检（搬瓦工使用教程配的脚本）

**登录后先跑一遍体检脚本，一次看清系统现状和下一步该做什么。** 这份搬瓦工使用教程配的脚本放在这个组织的仓库里：

**[bandwagonhost-first-steps](https://github.com/bandwagonhost-tutorials/bandwagonhost-first-steps)**：登录以后跑一遍，看清系统、内存、硬盘、BBR 加速、时区、防火墙和网站服务的现状，并告诉你下一步做什么。只读，不改任何设置。

```bash
curl -fsSL https://raw.githubusercontent.com/bandwagonhost-tutorials/bandwagonhost-first-steps/main/check.sh | bash
```

下载不下来的，换这个办法：

```bash
git clone https://github.com/bandwagonhost-tutorials/bandwagonhost-first-steps.git
bash bandwagonhost-first-steps/check.sh
```

下面是测试机（AlmaLinux 9）上的真实输出：

```text
系统        AlmaLinux 9.7
CPU         2 核
内存        1.0Gi 总共，728Mi 可用
硬盘        19G 总共，已用 8%
BBR 加速    bbr
时区        UTC (UTC, +0000)
防火墙      firewalld 运行中，放行的服务：cockpit dhcpv6-client ssh
在监听的端口  （SSH 端口）
网站服务    还没装
----
BBR 已经开了，不用再装。
时区是 UTC，日志时间比北京时间慢 8 小时。想改：timedatectl set-timezone Asia/Shanghai
防火墙没有放行 http。建站前执行：firewall-cmd --permanent --add-service=http --add-service=https && firewall-cmd --reload
还没有网站服务。照 README 第 4 步装 nginx，三条命令。
```

从这段输出能看出两件事：AlmaLinux 9 模板自带 BBR 加速，不用再装；这台测试机装了 firewalld，还没有放行网站端口，建站时要放行。系统模板默认不带防火墙，你的机器显示“没有运行防火墙”的话，放行那一步跳过。

## 第五步：搬瓦工搭建网站，三条命令装好 nginx

**搬瓦工搭建网站最省事的办法是装 nginx，三条命令就能装好。**下面的命令和输出都来自测试机，系统是 AlmaLinux 9；Debian、Ubuntu 把 `dnf` 换成 `apt`。

**装上并启动：**

```bash
dnf -y install nginx
systemctl enable --now nginx
systemctl is-active nginx
```

```text
active
```

**放一个页面，写站点配置**（把 `example.com` 换成你的域名）：

```bash
mkdir -p /var/www/demo
echo "<h1>我的第一个网站</h1>" > /var/www/demo/index.html
cat > /etc/nginx/conf.d/demo.conf <<'CONF'
server {
    listen 80;
    server_name example.com;
    root /var/www/demo;
    index index.html;
}
CONF
nginx -t && systemctl reload nginx
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**在服务器上先测一下：**

```bash
curl -i -H "Host: example.com" http://127.0.0.1/
```

```text
HTTP/1.1 200 OK
Content-Type: text/html
<h1>我的第一个网站</h1>
```

**装了防火墙的，放行网站端口**（体检显示“没有运行防火墙”就跳过）：

```bash
firewall-cmd --permanent --add-service=http --add-service=https
firewall-cmd --reload
firewall-cmd --list-services
```

```text
cockpit dhcpv6-client http https ssh
```

<img src="images/build-site.svg" alt="搭建网站四步：装 nginx，放页面写配置，本机测试返回 200，防火墙放行 http" width="100%">

*图：搭建网站的四步和每一步该看到的结果。*

最后到域名服务商那里，把域名的 A 记录指向服务器 IP，等几分钟，用浏览器打开域名就能看到页面。

## 接下来学什么

**网站跑起来以后，先把登录改安全、把快照备份做上，再按需要装宝塔或 Docker。**

<table>
<thead>
<tr><th width="284" align="left">想做的事</th><th width="750" align="left">要用到的</th></tr>
</thead>
<tbody>
<tr><td align="left">更安全地登录</td><td align="left">改 SSH 端口、用密钥登录、关掉密码登录</td></tr>
<tr><td align="left">不想敲命令建站</td><td align="left">装宝塔面板，在网页上点</td></tr>
<tr><td align="left">跑现成的程序</td><td align="left">装 Docker</td></tr>
<tr><td align="left">怕搞坏了</td><td align="left">KiwiVM 的快照和自动备份，搞坏了一键恢复</td></tr>
<tr><td align="left">想从头再来</td><td align="left">KiwiVM 重装系统，几分钟回到刚买时的样子</td></tr>
</tbody>
</table>

这些的详细步骤都在 [搬瓦工教程目录](https://www.bwhguide.com/tutorials/)里，每篇带截图。

## 常见问题

### 新手买搬瓦工哪个套餐？

**价格优先选 40G KVM PROMO，线路优先选 40G CN2 GIA-E。** 练手用 40G KVM PROMO 就够，2 GB 内存能装 nginx、Docker 和宝塔面板；访客在大陆、晚上用得多，选 CN2 GIA-E 更稳。更大的配置见[第一步里的全部在售方案](#第一步选套餐付款)。

### 搬瓦工教程里的命令在 Ubuntu 上能用吗？

**能，把 `dnf` 换成 `apt` 就行。**Ubuntu 的防火墙是 ufw，放行网站端口用 `ufw allow 80,443/tcp`。想换系统，在 KiwiVM 左侧的 Install new OS 里选，几分钟装好，原来的数据会清空。

### 忘了 root 密码怎么办？

**在 KiwiVM 里重新生成一个。** 左侧点 Root password reset，旧密码立即失效。

### 网站打不开先查什么？

**按顺序查三样：nginx 在不在跑、防火墙放没放行、域名指没指对。** 具体是：`systemctl is-active nginx` 是不是 active；装了防火墙的，`firewall-cmd --list-services` 里有没有 http；域名的 A 记录是不是指向了服务器 IP。在服务器上 `curl -i http://127.0.0.1/` 能返回 200，说明 nginx 没问题，问题在防火墙或域名解析。

### 买了不会用，能退款吗？

**新订单 30 天内可以申请退款，要同时满足官方服务条款里的几个条件。**退款会取消账户下的全部服务，账户里还有别的服务器在用就先想清楚。

[回到第一步：选套餐](#第一步选套餐付款)
