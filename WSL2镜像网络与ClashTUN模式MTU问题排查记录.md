# WSL2 镜像网络 + Clash TUN：MTU 9000 导致 HTTPS/TLS 异常（排查记录）

这份笔记记录一次“看起来像代理坏了、实际是 MTU 坑了两回”的排查过程与修复方案。环境是 Windows + WSL2，开启 `.wslconfig` 的 `networkingMode=mirrored`（镜像网络模式），Windows 侧使用 Clash Verge / mihomo 并启用 TUN（fake-ip）。

## 现象（表面看起来像代理问题）

- WSL 内访问 HTTPS 站点异常：`curl https://xxx -v` 经常卡在 TLS 握手阶段（ClientHello 发出后长时间无响应），`apt update`/`git` 等也会失败或卡住。
- 一度怀疑是：
  - 系统代理 / 环境变量（`http_proxy/https_proxy`）设置不对；
  - Clash 劫持、规则、DNS、PAC/绕过列表问题；
  - WSL 镜像网络模式不稳定。

但这些“代理层”改来改去并不能稳定解决，属于典型误判。

## 关键线索（真正的根因）

### 1) WSL 镜像网络下出现 `198.18.0.0/16` 网段 + 高 MTU 接口

在 WSL 内查看网卡：

```bash
ip -o link show | rg 'mtu'
ip -br a
```

当时看到（示例）：

- `eth0 mtu 9000`，并且地址常见为 `198.18.0.1/…`
- 另一块网卡（例如 `eth1`）是正常的局域网地址（如 `192.168.1.144/24`）且 `mtu 1500`

### 2) Clash TUN(fake-ip) 也常用 `198.18.0.0/16`

在 Clash Verge/mihomo 配置中能看到类似：

- `enable_tun_mode: true`
- `dns.fake-ip-range: 198.18.0.1/16`

这意味着：

- DNS 返回的 IP 可能是 `198.18.0.x`（fake-ip）
- 流量会在 TUN 层被接管并转发

### 3) 触发点：MTU=9000 与 TUN/fake-ip + 镜像网络组合导致路径 MTU/分片问题

一句话解释：

镜像网络模式下 WSL 的某些链路/虚拟网卡 MTU 可能是 9000；当 Clash 的 TUN/fake-ip 接管流量后，部分路径对大包/分片处理不一致，容易出现“TCP 能连、TLS 握手卡住”的现象（尤其是 HTTPS）。

所以看起来像“代理坏了”，其实是“底层链路 MTU 不匹配”。

## 如何快速确认就是这个坑

### 1) 看 DNS 是否走 fake-ip

```bash
curl -v https://www.google.com 2>&1 | rg -n 'IPv4:|Trying'
```

若输出里出现：

- `IPv4: 198.18.0.xx`
- `Trying 198.18.0.xx:443...`

说明 DNS 结果是 fake-ip，TUN 接管链路在工作。

### 2) 临时把高 MTU 网卡改为 1500，然后立刻重试

```bash
sudo ip link set dev eth0 mtu 1500
ip -o link show eth0 | rg 'mtu'
curl -I --noproxy '*' -m 8 https://www.google.com
```

如果 TLS 立刻恢复（能返回 `HTTP/2 200` 等），基本就坐实是 MTU 问题。

## 修复方案（推荐）

目标：让 WSL 的 `eth0`（镜像网络/198.18.x.x 那条链路）固定使用 `mtu 1500`。

### 方案 A：WSL 内 systemd 服务持久化（推荐）

创建服务：

```bash
sudo tee /etc/systemd/system/wsl-mtu-fix.service >/dev/null <<'EOF'
[Unit]
Description=WSL mirrored/TUN MTU fix (set eth0 mtu 1500)
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ip link set dev eth0 mtu 1500
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now wsl-mtu-fix.service
```

验证：

```bash
sudo systemctl --no-pager status wsl-mtu-fix.service
ip -o link show eth0 | rg 'mtu'
```

### 方案 B：使用 `/etc/wsl.conf` 在启动时执行命令（可作为兜底）

如果你启用了 systemd（`systemd=true`），也可以在 `/etc/wsl.conf` 的 `[boot]` 里加启动命令，例如：

```ini
[boot]
systemd=true
command = "sh -lc 'ip link set dev eth0 mtu 1500; ip link set dev eth1 mtu 1500'"
```

说明：

- `command` 会在 WSL 启动时执行
- 适合做轻量启动修复，但更推荐用 systemd service（更可控/可观测）

## 关于 fish / 环境变量代理（为什么当时“像是代理问题”）

这次排查里，我们把 fish 里强制设置的：

- `http_proxy=http://127.0.0.1:7890`
- `https_proxy=http://127.0.0.1:7890`

改回“默认不走 HTTP 代理”，并启用清理注入变量的逻辑：

- `set -e http_proxy` / `set -e https_proxy` / `set -e no_proxy` 等

核心点：

- Clash 的 TUN/fake-ip 是“网络层接管”，不依赖 `http_proxy/https_proxy` 环境变量；
- 之前 TLS 卡住时，通过强制 HTTP 代理有时“看起来改善”，但本质是在绕路，不是根因修复；
- MTU 修好后，即使不设置 `http_proxy`，fake-ip/TUN 也能正常工作（`curl -v` 仍可能解析到 `198.18.0.x`，但 TLS 不再卡）。

## 额外记录：宿主机访问自己的 LAN IP 可能不通（看起来也很诡异）

另一个容易误判的点：

- 其他局域网设备可以访问 `http://192.168.1.144:3400`
- 但宿主机自己访问 `http://192.168.1.144:3400` 反而超时

这在 Windows + WSL mirrored 下可能是 “本机访问自己外网 IP 的回环/hairpin 路径”问题：外部入站能走转发链路，但本机到本机 IP 不一定走同一条路径。

实用建议：

- 宿主机访问优先用 `http://localhost:3400`（Windows→WSL 的本地转发通常更稳）
- 外部设备访问再用 `http://192.168.1.144:3400`

## 参考链接

- WSL2 镜像网络模式与代理 TUN 模式冲突的解决方案（MTU 9000 → 1500）：https://www.horosama.com/archives/326
- V2EX：WSL2 今天史诗级更新（讨论镜像网络等）：https://www.v2ex.com/t/975098?p=2
- V2EX：wsl2 镜像网络模式与 clash tun 模式冲突的解决方案：https://www.v2ex.com/t/1000081

## 一句话结论

遇到“WSL 里 HTTPS/TLS 卡住、像代理坏了”的问题，先别急着改规则/代理：先看 `198.18.x.x` 与 `eth0 mtu 9000`，把 MTU 调到 1500 往往立刻见效。

