# 非 CS 小白的 VPS 自建网络手册 · V2.0

> 目标：搭建个人网络连接，并学习部署、验证与维护。适用于符合目标服务地区及账号政策的合法使用场景。网络连通不代表服务授权，也不能保证账号安全。
> 本版保留原作者的 Windows / Ubuntu 双协议实测架构，修订技术解释与安全注意事项。未进行新的部署测试，软件版本、菜单、价格和路径须现场核实。

## 如何让 AI 带你操作

将本文交给 AI，告诉它你的系统、软件版本和当前步骤。要求每次只给一个操作，说明是在本地 Git Bash、管理员 PowerShell 还是 VPS 执行，解释预期输出与回滚方式。先核对官方文档，再执行涉及管理员权限、网络或防火墙的命令。不要上传私钥、密码、订阅链接、API Key 或完整敏感日志。出现错误时先保留现场，不要连续执行未经检查的修复命令。

---

## 开始前必读

### 环境前提（不符合的话部分步骤需要调整）

| 项目 | 本文假设 |
|---|---|
| 电脑 | Windows 11（含 Git Bash） |
| 服务器 | Vultr 东京 · Ubuntu 22.04 · 1 核 1G |
| 客户端 | Clash Verge Rev |
| 域名 | 托管在 Cloudflare |
| 预计耗时 | 1.5 ~ 2 小时（第一次做） |

> 本文仅覆盖自建 VPS；其他服务商提供的代理产品不一定兼容本文配置。

### 你需要替换的占位符

全文出现下面这些词时，都要换成你自己的值：

| 占位符 | 换成什么 | 出现在 |
|---|---|---|
| `你的域名.xyz` | 你买的域名 | 第 2、6、7、15 步 |
| `node.你的域名.xyz` | 解析用的子域名 | 第 6、7、9 步 |
| `你的服务器IP` | VPS 的公网 IP | 第 5、6、7、9 步 |
| `vps_key` | 你本地生成的 SSH 密钥名 | 第 5 步 |
| `你的密码` | 自己设的 Hysteria2 密码 | 第 9、11 步 |

> 建议先把这张表里的值在记事本里写好，后面直接复制。

---

## 目录

| 阶段 | 步骤 |
|---|---|
| 一、准备 | 1 预算 · 2 买域名 · 3 域名接入 Cloudflare |
| 二、服务器 | 4 买 VPS · 5 首次登录加固 · 6 DNS 解析 |
| 三、服务端 | 7 装 Xray · 8 验证节点 · 9 装 Hysteria2 |
| 四、客户端 | 10 装 Clash Verge · 11 注入节点与分流 · 12 DNS 配置 ⚠️ |
| 五、网络隐私 | 13 IPv6 · 14 浏览器隐私 |
| 六、账号 | 15 可选邮件转发 · 16 服务验收 |
| 七、验收运维 | 17 验收清单 · 18 日常维护 · 19 故障排查 |

---

# 一、准备

## 步骤 1 · 预算与清单

| 项目 | 费用 | 说明 |
|---|---|---|
| 域名 | ≈ ¥10~70/年 | 阿里云/Cloudflare 都行，看后缀 |
| VPS | $5/月 ≈ ¥36/月 | 东京机房，1 核 1G |
| **合计** | **≈ ¥37~42/月** | 不含 Claude 订阅 |

需要准备：

- [ ] 一个能付美元的渠道（支付宝可直接付 Vultr）
- [ ] 一个常用邮箱（收验证邮件）
- [ ] Windows 电脑（本文以 Windows 11 + Clash Verge 为例）
- [ ] 手机（注册 Claude 时可能要收验证码）

费用为原作者估算，未实时核验；另计税费、续费、流量及订阅。共享或独立 IP 均不保证账号安全。

---

## 步骤 2 · 买域名

**为什么本方案使用域名**：便于按本文的域名证书流程部署 TLS，并在服务器地址变化时管理解析。域名邮箱不是注册服务的必要条件。

1. 打开 <https://dash.cloudflare.com> → 注册/登录
2. 左侧 **Domain Registration → Register Domains**
3. 搜索一个短域名（`.xyz` / `.top` 最便宜），加入购物车
4. 关闭所有加购项（WHOIS 隐私本身免费），结算
5. 付款后域名会自动出现在 **Websites** 列表里，NS 已经是 Cloudflare 的（`xxx.ns.cloudflare.com`）

**验证**：

```bash
nslookup -type=ns 你的域名.xyz 8.8.8.8
# 期望：返回两个 *.ns.cloudflare.com
```

> 如果域名是在别处买的（阿里云/Namecheap），需要先把 NS 改成 Cloudflare 给的那两个，等 10 分钟~24 小时生效。

---

## 步骤 3 · 域名接入 Cloudflare

在 Cloudflare 控制台 **Websites → 你的域名** 确认：

- [ ] 状态是 **Active**
- [ ] 确认 DNS 记录正确；灰云连接不受 Cloudflare SSL/TLS 模式控制
- [ ] 后面添加的 A 记录必须是**灰云（DNS only）**，不要开橙云

**为什么本方案使用灰云**：普通 Cloudflare CDN 不直接承载任意 TCP/UDP 代理协议。DNS 代理与 VPS 的对外出口地址是不同概念。

---

# 二、服务器

## 步骤 4 · 买 VPS

1. 打开 <https://www.vultr.com> → 注册 → 充值（最低 $10，支持支付宝）
2. **Deploy New Server**：

| 选项 | 选什么 | 理由 |
|---|---|---|
| Type | Cloud Compute — Shared CPU | 够用且便宜 |
| Location | **Tokyo, Japan** | 原作者实测约 200ms，实际因网络而异 |
| Image | **Ubuntu 22.04 LTS** | 原作者使用的版本，须核对支持周期 |
| Plan | vc2-1c-1gb（$5/月） | 1 核 1G / 25G SSD / 1TB 流量 |
| IPv6 | 关闭 | 少一个泄漏面 |
| SSH Keys | 优先在部署时配置 SSH 公钥 | — |

3. 部署完成后记下 **IP 地址**和 root 密码

> ⚠️ **支付注意**：信用卡可能被拒（`This transaction was denied by the credit card issuer`），直接换 Alipay。充值金额最低 $10，充 $5 会失败回滚。

---

## 步骤 5 · 首次登录与安全加固

### 5.1 生成密钥（本地 Windows，Git Bash）

```bash
ssh-keygen -t ed25519 -f ~/.ssh/vps_key -C "vps-node"
# 建议设置 passphrase，并妥善保管私钥
```

### 5.2 上传公钥

```bash
ssh-copy-id -i ~/.ssh/vps_key.pub root@你的服务器IP
# 提示时输入 Vultr 给的 root 密码
```

### 5.3 测试免密登录

```bash
ssh -i ~/.ssh/vps_key root@你的服务器IP "hostname && date -u"
```

### 5.4 服务端基础加固

保留当前 SSH 会话，备份 SSH 配置并检查 sshd_config.d 中的覆盖项。优先创建普通 sudo 管理员并验证登录。以下为原作者 root 部署流程；修改后另开窗口验证，失败时使用原会话或云控制台恢复。

```bash
# 关掉密码登录（先确认密钥能登进去再执行！）
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
sshd -t && systemctl reload ssh

# 防火墙：只开必要端口
apt-get update -qq && apt-get install -y ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 443/udp     # Hysteria2 用
ufw --force enable
ufw status
```

> ⚠️ 执行 `ufw --force enable` 前务必确认 22/tcp 已放行，否则会把自己锁在外面。

### 5.5 时间同步（证书校验依赖系统时间）

```bash
timedatectl set-timezone UTC
timedatectl set-ntp true
date -u
```

---

## 步骤 6 · 添加 DNS 解析

Cloudflare → **DNS → Records → Add record**：

| 类型 | 名称 | 内容 | 代理状态 |
|---|---|---|---|
| A | `node` | `你的服务器IP` | **DNS only（灰云）** |

最终域名形如 `node.你的域名.xyz`。

**验证**（等 1~2 分钟）：

```bash
nslookup node.你的域名.xyz 8.8.8.8
# 期望：Address = 你的服务器IP
```

> 如果返回空，检查记录、NS 委派、缓存及解析器错误，不能直接认定为缓存问题。

---

# 三、服务端

## 步骤 7 · 安装 Xray（v2ray-agent 八合一脚本）

**用途**：TCP + TLS 线路，作为手动备用。两条协议共用 VPS 与证书，不构成高可用。

```bash
ssh -i ~/.ssh/vps_key root@你的服务器IP

# 原作者使用的脚本地址：执行前核对官方仓库、固定版本并审查脚本；不要盲目执行 master 最新内容
wget -O /root/install.sh https://raw.githubusercontent.com/mack-a/v2ray-agent/master/install.sh
bash /root/install.sh
```

菜单路径：

```
1. 安装 / 2. 任意门 / 3. 查看账号 / ...
→ 选 1（安装）
→ 选 VLESS_TCP_TLS_Vision（第 1 项）
→ 输入域名：node.你的域名.xyz
→ 是否自动配置 TLS：y
```

脚本会自动：

1. 用 acme.sh 申请 Let's Encrypt 证书（90 天）
2. 生成 UUID
3. 写入 systemd 服务并启动 Xray
4. 生成订阅文件

**关键文件**：

| 路径 | 内容 |
|---|---|
| `/etc/v2ray-agent/xray/conf/02_VLESS_TCP_inbounds.json` | 节点配置（UUID 在这里） |
| `/etc/v2ray-agent/tls/node.域名.crt` / `.key` | 证书 |
| `/etc/v2ray-agent/subscribe_local/` | 订阅文件 |

**验证**：

```bash
systemctl is-active xray          # 期望 active
ss -tlnp | grep 443               # 期望 xray 在监听
```

**证书自动续期**（脚本已装 cron，确认一下）：

```bash
crontab -l | grep -i renew
# 期望有：30 1 * * * ... RenewTLS ...
```

---

## 步骤 8 · 验证节点（先别急着装 HY2）

先按步骤 10 安装客户端，再导入 VLESS 节点，确认**能上网、出口是 VPS IP**，再继续。

```bash
# 客户端侧
curl -x http://127.0.0.1:7897 https://api.ipify.org
# 期望：你的服务器IP
```

这一步不通就不要往下走 —— 后面所有问题都会被误判成 HY2 的问题。

---

## 步骤 9 · 安装 Hysteria2

**为什么加这个**：原作者在特定晚高峰测得 TCP 约 0.7 Mbps、Hysteria2 约 20+ Mbps。该结果不是性能保证；UDP 也可能受限。

### 9.1 装二进制

```bash
# 原作者安装方式（执行前核对官方发布版本与脚本内容）
bash <(curl -fsSL https://get.hy2.sh/)
hysteria version
```

### 9.2 写配置

**端口选 443/UDP**：TCP 与 UDP 可使用相同数字端口，实际性能取决于网络。

```bash
mkdir -p /etc/hysteria
cat > /etc/hysteria/config.yaml <<'EOF'
listen: :443

tls:
  cert: /etc/v2ray-agent/tls/node.你的域名.xyz.crt
  key: /etc/v2ray-agent/tls/node.你的域名.xyz.key

auth:
  type: password
  password: 换成你自己的强密码

bandwidth:
  up: 30 mbps
  down: 50 mbps

masquerade:
  type: proxy
  proxy:
    url: https://news.ycombinator.com/
    rewriteHost: true
EOF
```

> 带宽配置与拥塞控制行为取决于客户端和服务端版本及协商设置，请核对对应版本官方文档。
>
> `masquerade` 让服务端在浏览器直接访问时伪装成一个正常网站，提供普通 HTTP 请求的响应；并非连接必需项。

### 9.3 systemd 服务

先检查安装器是否已创建服务，避免重复启动。限制含密码的配置文件权限；确认服务账户仍能读取证书。

```bash
cat > /etc/systemd/system/hysteria.service <<'EOF'
[Unit]
Description=Hysteria2 Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hysteria server -c /etc/hysteria/config.yaml
Restart=on-failure
RestartSec=3
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now hysteria
systemctl status hysteria --no-pager
```

**验证**：

```bash
ss -ulpn | grep ':443 '
# 期望：UNCONN ... *:443 ... users:(("hysteria",...))
journalctl -u hysteria -n 5 --no-pager
# 期望最后一行：server up and running {"listen": ":443"}
```

### 9.4 放行 UDP

```bash
ufw allow 443/udp
ufw status | grep 443
# 必须能看到 443/udp 这一行（只有 443/tcp 是不够的）
```

> ⚠️ 这一步最容易漏。`ufw allow 443/udp` 如果加了 `>/dev/null 2>&1`，失败了你也看不见。

### 9.5 证书续期

确认实际证书路径、续期任务及服务的证书重新加载机制。优先采用官方支持的续期后 reload/restart 机制，而不是每天固定重启。修改前备份并验证，避免无谓中断。

### 9.6 服务端自检（重要）

**在 VPS 本机**用 hysteria 客户端连自己，可以完全排除网络因素，直接验证服务端配置对不对：

```bash
cat > /tmp/hc.yaml <<'EOF'
server: 你的服务器IP:443
auth: 你的密码
tls:
  sni: node.你的域名.xyz
socks5:
  listen: 127.0.0.1:1080
EOF

nohup hysteria client -c /tmp/hc.yaml > /tmp/hc.log 2>&1 &
sleep 3
curl -s -m 10 --socks5-hostname 127.0.0.1:1080 -o /dev/null -w "%{http_code}\n" http://www.gstatic.com/generate_204
# 期望：204

pkill -f "hysteria client -c /tmp/hc.yaml"
rm -f /tmp/hc.yaml /tmp/hc.log
```

如果这一步是 204，说明本机测试路径成功，但不能排除公网防火墙、路由、MTU 或外部网络故障。

---

# 四、客户端

## 步骤 10 · 安装 Clash Verge Rev

1. 下载：<https://github.com/clash-verge-rev/clash-verge-rev/releases>
2. 安装后打开，**设置 → 内核 → 打开 TUN 模式**（需要管理员权限，UAC 要点"是"）
3. 导入订阅：把 v2ray-agent 生成的订阅链接粘进 **订阅 → 新建**

**验证内核在跑**：

```bash
curl -s http://127.0.0.1:9097/version
# 期望：{"meta":true,"version":"v1.19.x"}
```

> 外部控制器地址和密钥在 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\config.yaml`。

---

## 步骤 11 · 注入 HY2 节点与分流规则

Clash Verge 的**全局扩展脚本**（Script.js）可以在每次加载订阅时自动插入节点和规则，换订阅也不会丢。

> 注意：这里的「全局」指脚本作用范围，**不是**代理模式里的「全局」，两个词容易混。

路径：

```
%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\profiles\Script.js
```

内容：

```js
// Hysteria2 节点（UDP/QUIC，抗丢包）
function main(config) {
  config.proxies = config.proxies || [];

  config.proxies.unshift({
    "name": "东京-HY2",
    "type": "hysteria2",
    "server": "node.你的域名.xyz",
    "port": 443,
    "password": "你的密码",
    "sni": "node.你的域名.xyz",
    "skip-cert-verify": false,
    "up": "30 Mbps",
    "down": "50 Mbps"
  });

  config["proxy-groups"] = config["proxy-groups"] || [];
  config["proxy-groups"].unshift({
    "name": "HY2组",
    "type": "select",
    "proxies": ["东京-HY2"]
  });

  config.rules = config.rules || [];
  config.rules = [
    "DOMAIN-SUFFIX,claude.ai,HY2组",
    "DOMAIN,api.anthropic.com,HY2组",
    "DOMAIN,platform.claude.com,HY2组",
    "DOMAIN,claude.com,HY2组",
    "DOMAIN,console.anthropic.com,HY2组",
    "DOMAIN-SUFFIX,ip.net.coffee,HY2组",
    "DOMAIN-SUFFIX,cleanip.io,HY2组",
    "DOMAIN-SUFFIX,speed.cloudflare.com,HY2组",
    "DOMAIN-SUFFIX,l.google.com,HY2组",
    "DOMAIN-SUFFIX,stun.services.mozilla.com,HY2组"
  ].concat(config.rules);

  // 把 HY2组 注入这些分组，保证单一出口一致
  const wantGroups = [/漏网之鱼/, /选择节点/, /Cloudflare/];
  (config["proxy-groups"] || []).forEach(g => {
    if (!wantGroups.some(re => re.test(g.name || ""))) return;
    g.proxies = g.proxies || [];
    if (g.proxies.indexOf("HY2组") < 0) { g.proxies.unshift("HY2组"); }
  });

  return config;
}
```

改完 **重启 Clash Verge**，然后：

1. **代理模式选「全局」**（我实际用的是这个）
2. 在「代理」页把 `HY2组` 选成 `东京-HY2`
3. 如果你要用规则模式，再把 `🐟 漏网之鱼`、`🌩️ Cloudflare`、`🔰 选择节点` 都选成 `HY2组`

**模式说明**：全局模式和规则模式的行为不同；请在客户端确认实际生效的配置和所选节点。原配置没有自动切换至 Xray 的机制，备用线路需要手动选择。不要把节点可用性等同于所有应用连接正常。

**验证节点延迟**：

```bash
# 用控制器 API 测（比看界面准）
curl "http://127.0.0.1:9097/proxies/%E4%B8%9C%E4%BA%AC-HY2/delay?timeout=8000&url=http%3A%2F%2Fwww.gstatic.com%2Fgenerate_204"
# 期望：{"delay":300} 左右
```

---

## 步骤 12 · DNS 配置 ⚠️ 最容易翻车的一步

路径：

```
%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\dns_config.yaml
```

**能用的内容**：

```yaml
default-nameserver:
- 223.5.5.5
- 119.29.29.29
direct-nameserver-follow-policy: false
enable: true
enhanced-mode: fake-ip
fake-ip-filter:
- '*.lan'
- '*.local'
- '*.arpa'
- time.*.com
- ntp.*.com
- +.market.xiaomi.com
- localhost.ptlogin2.qq.com
- '*.msftncsi.com'
- www.msftconnecttest.com
fake-ip-filter-mode: blacklist
fake-ip-range: 198.18.0.1/16
listen: :53
nameserver:
- https://1.1.1.1/dns-query#HY2组
- https://8.8.8.8/dns-query#HY2组
- https://223.5.5.5/dns-query
- 223.5.5.5
- 119.29.29.29
prefer-h3: false
proxy-server-nameserver:
- 223.5.5.5
- 119.29.29.29
respect-rules: false
use-hosts: false
use-system-hosts: false
```

### DNS 配置说明

原作者遇到过节点域名解析与代理连接之间的循环依赖，改用独立 DNS 后恢复。此为特定环境的实测配置，并非通用铁律。`proxy-server-nameserver` 并非只能使用纯 IP；DoH 支持和解析行为需核对 Mihomo 版本。`nameserver` 列表也不保证按顺序故障切换。修改前备份配置，核对本地监听端口及实际生效的配置。

**验证**：

```bash
# 用 mihomo 的 DNS 解析一个域名
nslookup claude.ai 127.0.0.1
# 期望：返回 198.18.x.x（fake-ip，正常）
```

---

# 五、网络隐私与连接检查

## 步骤 13 · IPv6 检查

IPv6 是否经过预期网络路径取决于客户端与系统路由。不要默认禁用网卡 IPv6；先检查实际连接和路由，必要时参考系统及客户端官方说明，并保留恢复方式。

## 步骤 14 · 浏览器隐私

WebRTC、DNS 与浏览器隐私设置可用于检查网络行为，但第三方检测评分不是 Anthropic 风控评分。无需为了服务使用而改变真实时区、语言或身份信息。浏览器设置也不能替代命令行应用的连通性验证。

# 六、账号与服务

## 步骤 15 · 可选邮件转发

Cloudflare Email Routing 是邮件转发服务，与网络部署无直接关系，也不是完整邮箱服务。按实际邮件需求配置，避免覆盖已有 MX 记录。

## 步骤 16 · 服务验收

先确认实际所在地区及账号符合服务提供商政策，再通过官方客户端或网站完成正常认证与功能测试。不要将代理连接、IP 检测结果或 HTTP 响应视为账号授权。

# 七、验收与运维

## 步骤 17 · 验收清单

### 17.1 网络层

```bash
# 出口 IP
curl -x http://127.0.0.1:7897 https://api.ipify.org
# 期望：你的服务器IP

# 出口地理
curl -x http://127.0.0.1:7897 -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "^(ip|loc)="
# 期望：ip=你的服务器IP  loc=JP

# HTTP 响应检查（401 通常表示缺少有效凭证；403 表示请求被拒绝）
curl -x http://127.0.0.1:7897 -s -o /dev/null -w "%{http_code}\n" https://api.anthropic.com/v1/models
# 期望：401

# IPv6 连通性检查
curl -6 -m 5 https://api6.ipify.org
# 记录实际结果，不要求失败
```

### 17.2 服务端

```bash
ssh -i ~/.ssh/vps_key root@你的服务器IP '
  systemctl is-active xray hysteria
  ss -ulpn | grep ":443 "
  journalctl -u hysteria -n 3 --no-pager
'
```

### 17.3 功能验收

- [ ] 两种协议分别测试，记录实际延迟与稳定性。
- [ ] 确认目标应用本身能够正常连接（在服务授权范围内）。
- [ ] 重启客户端和服务器后复测，检查证书有效期及配置恢复能力。
- [ ] 第三方检测结果仅作为网络诊断参考，不作为账号安全保证。

---|---|
| <https://ip.net.coffee/claude/> | 信任评分、真实 IP 是否泄漏 |
| <https://cleanip.io/claude> | 地区、WebRTC、分流一致性 |
| <https://browserleaks.com/webrtc> | 只能有一个公网 IP |

**通过标准**：

- [ ] 真实 IP：未泄漏
- [ ] WebRTC 公网 IP = Claude 出口 IP（`你的服务器IP`）
- [ ] 时区：Asia/Tokyo
- [ ] 语言：en-US
- [ ] IP 库代理标记：未命中
- [ ] 「机房 IP」一项不用管，页面本身标注不扣分

> 机房 IP 的信任分上限大约 87~90 分。想上 95+ 只能上住宅 IP（贵 10 倍以上），对 Claude 使用没有必要。

---

## 步骤 18 · 日常维护

### 18.1 每天开机先跑一条命令

```bash
curl -s https://claude.ai/cdn-cgi/trace | grep -E "^(ip|loc)="
```

| 返回 | 含义 |
|---|---|
| `ip=你的服务器IP` `loc=JP` | ✅ 正常 |
| `ip=你的真实IP` `loc=CN` | ❌ 实际出口与预期不一致，检查路由、代理和 TUN 状态 |

### 18.2 每周

```bash
ssh -i ~/.ssh/vps_key root@你的服务器IP '
  systemctl is-active xray hysteria
  df -h / | tail -1
  journalctl -u hysteria --since "7 days ago" | grep -c "authentication failed"
'
```

### 18.3 每月

- [ ] 确认证书没到期：`openssl x509 -in /etc/v2ray-agent/tls/*.crt -noout -enddate`
- [ ] 确认 Vultr 余额够扣（欠费会直接关机）
- [ ] 备份 `/etc/v2ray-agent/` 和 `/etc/hysteria/config.yaml`

### 18.4 订阅信息保管

- ❌ 订阅链接、UUID、`vless://` / `hysteria2://` 链接**不发群、不截图、不提交 Git**
- ❌ 账号不共享
- ✅ 只放在本地密码管理器

---

## 步骤 19 · 故障排查（真实案例）

### 案例一 · HY2 显示 timeout，但服务端一切正常 ⭐

**现象**：

- Clash 界面 `HY2组 / 东京-HY2 / timeout`
- 服务端 `systemctl is-active hysteria` = active
- 服务端日志 `server up and running {"listen": ":443"}`
- 服务端日志**没有** `client connected`

**排查过程**（这几步能定位 90% 的 HY2 问题）：

```bash
# ① 服务端抓包：客户端的数据包到底有没有到？
ssh root@VPS 'timeout 20 tcpdump -ni any "udp port 443" -c 20'
# 客户端同时点一次延迟测试
```

结果：包**到了**，服务端也回包了 → 说明部分 UDP 报文可达，但不能排除路径问题。

```bash
# ② 服务端自检：用 hysteria 客户端连自己
# 见步骤 9.6
```

结果：**204，6ms** → 本机路径可用，仍需检查外部网络与客户端。

```bash
# ③ 看客户端内核日志
curl -s -N "http://127.0.0.1:9097/logs?level=debug" | grep -i "dial HY2"
```

关键日志：

```
[T] dial HY2组 mihomo --> 1.1.1.1:443 error: http3: parsing frame failed: timeout
[TCP] dial HY2组 mihomo --> 1.1.1.1:443 error: context deadline exceeded
```

**原作者推测的原因**：`dns_config.yaml` 里

```yaml
proxy-server-nameserver:
- https://1.1.1.1/dns-query     # ❌
```

要用 DoH 解析节点域名 → DoH 请求可能被分流到 `HY2组` → 连 HY2 又要先解析节点域名 → **死循环**。

**修复**：

```yaml
proxy-server-nameserver:
- 223.5.5.5          # ✅ 纯 IP，不走代理
- 119.29.29.29
```

同时 `default-nameserver` 也改成纯 IP。重启 Clash Verge，HY2 立刻恢复（实测 296ms）。

**这个坑的特征**：服务端完全正常，客户端请求会**挂死**（不是快速失败），API 请求 30 秒都不返回。

---

### 案例二 · 节点能连，但 Claude 打不开 / API 返回 403

**先跑这条命令**：

```bash
curl -s https://claude.ai/cdn-cgi/trace | grep -E "^(ip|loc)="
```

| 返回 | 结论 |
|---|---|
| `ip=你的服务器IP` `loc=JP` | 该测试路径可达，继续检查应用和权限 |
| `ip=你的真实IP` `loc=CN` | 出口与预期不一致，见案例三 |

注意区分：`api.anthropic.com` 返回 **401** 是正常的（缺 key），返回 **403** 表示请求被拒绝，可能来自服务端、CDN 或其他中间层，不能仅凭状态码定位。

---

### 案例三 · TUN 静默关闭（最凶险）⭐

**现象**：Clash 界面一切正常，节点已选、模式正确，但实际流量全部直连。

**为什么凶险**：系统代理只对遵守系统代理的程序生效（浏览器、部分 App）。不同应用对系统代理、环境变量和自身代理配置的支持不同。TUN 关闭可能改变实际网络路径，需要逐个验证。

**诱因**：

1. 启动时 TUN 创建失败（UAC 被拒 / `clash-verge-service` 服务异常）
2. 系统休眠唤醒后 TUN 网卡丢失
3. 手动关过 TUN 忘了开回来

**修复**：

```powershell
Get-Process clash-verge | Stop-Process -Force
Start-Process '你的安装路径\clash-verge.exe'
```

确认回来后：

```bash
curl -s https://claude.ai/cdn-cgi/trace | grep ip=
```

**建议**：每次重启电脑都先跑这条命令。界面"已连接"≠ 流量真的在走代理。

---

### 案例四 · 改了配置后所有节点消失

**原因**：`dns_config.yaml` 语法错误或版本不兼容，导致整个配置解析失败，Clash 回退到空配置。

**修复**：

```bash
cd "$APPDATA/io.github.clash-verge-rev.clash-verge-rev"
ls -la dns_config.yaml.bak*
cp dns_config.yaml.bak2 dns_config.yaml
# 重启 Clash Verge
```

**预防**：每次改 DNS 配置前先备份。

---

### 案例五 · SSH 突然连不上

**原因**：`🐟 漏网之鱼` 被设成了走代理组，而那个组里唯一的节点刚好挂了，SSH 流量也被带着一起挂。

**修复**：让 `漏网之鱼` 指向一个活着的中转，或者本地用手机热点直连 SSH。

```bash
# 通过 API 改（比点界面快）
curl -X PUT "http://127.0.0.1:9097/proxies/$(python -c 'import urllib.parse;print(urllib.parse.quote("🐟 漏网之鱼",safe=""))')" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{"name":"HY2组"}'
```

> 注意：`Content-Type` 应正确编码 URL 与 JSON，并核对控制器认证要求。

---

## 附录 · 一分钟速查

```bash
# ── 服务端 ──────────────────────────────
systemctl status xray hysteria            # 服务状态
ss -ulpn | grep ':443 '                   # HY2 是否监听
journalctl -u hysteria -f                 # 实时日志
ufw status                                # 防火墙
openssl x509 -in /etc/v2ray-agent/tls/*.crt -noout -enddate

# ── 客户端 ──────────────────────────────
curl -s http://127.0.0.1:9097/version     # 内核活着吗
curl "http://127.0.0.1:9097/proxies/东京-HY2/delay?timeout=8000&url=http://www.gstatic.com/generate_204"
curl -s -N "http://127.0.0.1:9097/logs?level=debug" | grep -i dial   # 连接日志

# ── 验收 ────────────────────────────────
curl -s https://claude.ai/cdn-cgi/trace | grep -E "^(ip|loc)="   # 最关键的一条
curl -x http://127.0.0.1:7897 -s -o /dev/null -w "%{http_code}\n" https://api.anthropic.com/v1/models
curl -6 -m 5 https://api6.ipify.org                              # 记录结果
```

---

## 一页纸总结

- 基础：VPS、Ubuntu、域名 DNS、TLS、SSH 与防火墙。
- 双协议：Xray TCP 与 Hysteria2 UDP，共用服务器，手动备用。
- 客户端：Clash Verge Rev / Mihomo；实际版本、端口与认证设置须核对。
- 运维：安全更新、证书检查、备份恢复、应用级验收。
- 成本：原作者 VPS 约 36 元/月，域名及其他费用另计。


## 发布前验证清单

记录 Ubuntu、Xray、Hysteria2、Mihomo、Clash Verge Rev 的实际版本；在干净环境逐步复测。确认 SSH 有恢复入口、云防火墙与 UFW 一致、本地控制器仅监听可信接口且启用认证、配置备份加密、系统安全更新启用。本文保留原作者部分命令与故障案例，未验证最新软件兼容性，不应整段盲目复制执行。