# sjtu-pan

上海交通大学新交大云盘（`pan.sjtu.edu.cn`，基于腾讯 SMH）的轻量单文件命令行工具，适合在无桌面 Linux 服务器（SSH / `tmux`）和 macOS 上批量传输大文件与数据集。

> 非官方第三方工具，与上海交通大学无关。仅依赖 Python 3.10+ 和 `requests`。

## 特性

- **终端扫码登录**：直连 jAccount 官方扫码 WebSocket，在终端内直接渲染二维码（用 **交我办 / My SJTU App** 扫码，每分钟自动刷新），也支持 `--token` / `--jacookie` 手动导入。
- **凭据安全 & 自动续期**：不接触账号密码，凭据保存在 `~/.config/sjtu-pan/config.json`（目录 `700`、文件 `600`）；若登录时下发了 `JAAuthCookie`，`user_token` 过期时会自动尝试静默续期。
- **高速断点续传下载**：解析 S3/COS 预签名直链，自动优先调用 `aria2c -c -x 8`（未安装则回退 `curl -C -`）；直链通过 stdin 传递（不出现在 `ps` 中），超时或过期后自动刷新直链续传。
- **大文件并发分片上传**：默认 `16 MiB` 分片 × 4 并发，超大文件自动翻倍分片大小（满足 10,000 分片上限，无 20 GB 限制），支持断点续传（`~/.config/sjtu-pan/uploads/`）。
- **个人空间 + 群组空间 + 分享链接**：支持 `spaces` 查看并通过 `--space` 切换；`ls` / `du` / `get` / `stat` / `url` 均支持直接传入分享链接（无需先转存，公开分享甚至无需登录，支持提取码与 10 分钟临时令牌自动续期）。
- **一键统计大小（`du`）**：并发扫描统计单个文件、文件夹或分享链接的总大小、文件数与子目录数，支持 `-d` 展开深度与排序。
- **默认直连**：默认忽略环境变量中的 `HTTP(S)_PROXY`，避免大流量误走本地代理（需要走代理时加 `--use-env-proxy`）。

## 安装

环境要求：Linux / macOS，Python 3.10+，`requests`，以及 `curl`（推荐额外安装 `aria2` 开启多线程下载）。

**方式一：克隆仓库（推荐）**

```bash
git clone https://github.com/Urutoramarin2000/sjtu-pan.git ~/sjtu-pan
pip install --user requests   # 若系统尚未自带 requests
mkdir -p ~/.local/bin
ln -sf ~/sjtu-pan/sjtu-pan ~/.local/bin/sjtu-pan
```

**方式二：单文件直接下载**

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/Urutoramarin2000/sjtu-pan/main/sjtu-pan -o ~/.local/bin/sjtu-pan
chmod +x ~/.local/bin/sjtu-pan
```

**可选：安装 `aria2c`（开启多线程下载）**

```bash
# Ubuntu / Debian
sudo apt install aria2

# macOS
brew install aria2
```

> 无 `sudo` 权限时，将 `aria2c` 放在 `~/.local/bin/aria2c`（即使不在非交互式 SSH 的 `PATH` 中）也能被自动识别。

## 使用

### 登录与查看状态

```bash
sjtu-pan login                 # 终端显示二维码，用交我办 App 扫码
sjtu-pan login --ascii         # 旧终端字体错位时使用纯 ASCII 渲染
sjtu-pan login --qr-file qr.png # 同时导出二维码 PNG
sjtu-pan login --token         # 兜底：粘贴浏览器 Cookie 中的 USER_TOKEN（不回显）
sjtu-pan login --jacookie      # 兜底：粘贴 jaccount.sjtu.edu.cn 的 JAAuthCookie
sjtu-pan whoami                # 查看账号、配额与 token 状态
sjtu-pan spaces                # 列出个人空间与群组空间
sjtu-pan logout                # 清除本地保存的凭据
```

### 浏览、下载与上传

```bash
sjtu-pan ls -l /                           # 列目录（-r 递归）
sjtu-pan du /Data                          # 一键看文件夹大小（默认展开 1 层，按大小降序）
sjtu-pan du /Data -d 0                     # 仅看总大小与文件数
sjtu-pan du /Data -d 2 --dirs-only         # 展开 2 层，仅看子目录
sjtu-pan stat /Data/big.tar                # 查看元信息
sjtu-pan search 关键词                      # 全局搜索（加 --exact 精确匹配）
sjtu-pan url /Data/big.tar                 # 打印临时预签名下载直链

# 直接浏览 / 统计 / 下载分享链接（公开分享无需登录，无需转存）
sjtu-pan ls "https://pan.sjtu.edu.cn/web/share/<token>" -l -p <提取码>
sjtu-pan du "https://pan.sjtu.edu.cn/web/share/<token>" -p <提取码>
sjtu-pan get "https://pan.sjtu.edu.cn/web/share/<token>" ./ -p <提取码>
sjtu-pan get "https://pan.sjtu.edu.cn/web/share/<token>" ./ -p <提取码> --subpath /dir/file.tar
# 也支持直接粘贴含“提取码: xxxx”的整段分享文本：
sjtu-pan get "链接: https://pan.sjtu.edu.cn/web/share/<token>, 提取码: xxxx" ./

# 下载（大任务建议放在 tmux 中执行）
sjtu-pan get /Data/big.tar ./              # 单文件下载（自动断点续传）
sjtu-pan get -x 16 /Data/big.tar ./        # 调整 aria2c 连接数
sjtu-pan get --engine curl /Data/big.tar . # 强制使用 curl
sjtu-pan get -r -j 4 /Data/dataset ./      # 递归并发下载目录（跳过已存在同大小文件）

# 上传
sjtu-pan put ./big.tar /Data/              # 单文件上传（自动分片与断点续传）
sjtu-pan put -w 6 --chunk-mb 32 ./huge.tar /Data/
sjtu-pan put -r -j 2 ./dataset /Data/      # 递归上传目录（默认 skip，--overwrite 覆盖）

# 操作群组空间（支持空间名或 space_id）
sjtu-pan ls -l --space 空间名 /
sjtu-pan get --space 空间名 /path/to/file ./

# 目录管理
sjtu-pan mkdir /Data/new
sjtu-pan mv /Data/old.tar /Data/new.tar
sjtu-pan rm /Data/unused.tar               # 默认移入回收站（--permanent 永久删除）
```

## 安全说明

- 登录凭据仅保存在本机 `~/.config/sjtu-pan/config.json`（权限 `600`），也可通过环境变量 `SJTU_PAN_CONFIG` / `SJTU_PAN_USER_TOKEN` 覆盖，**请勿将配置文件提交到任何仓库**。
- 仓库中的 `DEFAULT_SSO_CODE` 为交大云盘公开的 SSO 入口标识，不包含任何个人认证信息。

## 致谢与许可

接口参考了 [1357310795/TboxWebdav](https://github.com/1357310795/TboxWebdav) 与 [Mccount666/sjtu-pan-mcp](https://github.com/Mccount666/sjtu-pan-mcp)。

采用 [MIT License](LICENSE) 开源。
