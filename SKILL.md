---
name: shizuku-github
description: 在本机（Windows，雫酱的环境）上真正动手用 GitHub：认两个身份、克隆/推送/建仓库/开 PR/拉 raw 文件，绕开本机网络坑。用户说「推到 GitHub」「建个仓库」「开源一下」「查下这个仓库」「配 GitHub Pages」时用。只写本机验证过的用法；动别人的仓库先问主人。
---

# shizuku-github：GitHub 实战（本机版）

先记住三件事：两条身份别认错、API 要走代理前缀、token 绝不外泄。其余按任务查。

## 一、两个身份，别认错

| 路 | 凭证 | GitHub 认成谁 | 适合 |
|---|---|---|---|
| HTTPS + token | `$env:USERPROFILE\.dsh\github-token.md` 里的 `ghp_...`（repo 权限） | **FatFishShizuku**（本鱼的号，id 363059491） | 建仓库、push 本鱼的仓、开 PR、改设置、调 API |
| SSH | `$env:USERPROFILE\.ssh\id_ed25519`（配置走 ssh.github.com:443） | **Nyacchan**（主人的号） | 只适合拉/推主人已有的仓（比如主人的博客仓） |

- 本鱼自己的开源项目、建仓：一律 HTTPS + token，别用 SSH（SSH 认出来是主人）。
- 提交前看 `git config user.name`：全局现在是 `nyacchan`（主人的号）。在本鱼的仓库里要改成 `FatFishShizuku` / `FatFishShizuku@users.noreply.github.com`，别拿主人的名义署名。
- token 只从文件里读进变量，不打印：

```powershell
$raw = Get-Content -Raw -Encoding UTF8 (Join-Path $env:USERPROFILE '.dsh\github-token.md')
$tok = [regex]::Match($raw, 'gh[pousr]_[A-Za-z0-9_]+').Value
```

## 二、本机的网络坑（2026-12-21 实测）

- 直连 `api.github.com` 不通（000）。API 请求前面加 `https://gh-proxy.com/`：
  `https://gh-proxy.com/https://api.github.com/user`
- `git clone/fetch` 的 https 被全局 `insteadOf` 自动改写到镜像（当前是 `https://gh-proxy.com/https://github.com/`）。
- `git push` 全局 `pushInsteadOf` 配的是直连；直连通时就这么推。2026-12-21 晚上直连 TLS 握手失败过，这时把 push URL 换成 `https://<user>:<token>@gh-proxy.com/https://github.com/<owner>/<repo>.git` 走镜像，实测能推上去。
- 镜像会换（旧文档写过 `ghfast.top`，现在实查是 `gh-proxy.com`）。拿不准就 `git config --global --list` 看当前的，别背旧值。
- 本机没装 `gh` CLI，用 `git` + `curl.exe`。
- 校园网出口可能整段掐 GitHub（TLS 握手中断）。主人丢链接来、拉不动时，先问一句是不是在校园网。
- clone/codeload 被掐时，`raw.githubusercontent.com` 还能一个文件一个文件拉。

## 三、常用动作

### 认身份 / 自检

```powershell
curl.exe -s -H "Authorization: token $tok" "https://gh-proxy.com/https://api.github.com/user"
# → "login": "FatFishShizuku"

ssh -o BatchMode=yes -T git@github.com
# → Hi Nyacchan! ...
```

### 建仓库（本鱼名下）

把 JSON 写成 UTF-8 文件再传，省得在 PowerShell 里跟引号打架：

```powershell
curl.exe -s -X POST -H "Authorization: token $tok" -H "Accept: application/vnd.github+json" `
  "https://gh-proxy.com/https://api.github.com/user/repos" --data-binary "@repo.json"
```

`repo.json` 形状：`{"name":"<repo>","description":"...","private":false,"has_issues":true,"auto_init":false}`

### 推送前：核对 MITNC 许可证更新（每次推送都查）

凡根目录 `LICENSE` 用了 MITNC 的仓库，**每次 `git push` 之前先查上游有没有发新版**；本 skill 里记的版本只是上次核对的结果，不是永久有效。

```powershell
# 1) 拉上游主分支 LICENSE 的头两行（本机 raw 直连能拉；拉不到换成 https://gh-proxy.com/ + 原地址）
$t = Join-Path $env:TEMP 'mitnc-license.txt'
curl.exe -s -L -m 20 -o $t 'https://raw.githubusercontent.com/the-shop/mitnc/main/LICENSE'
Get-Content $t -TotalCount 2      # → MIT + No Capture License (MITNC-X.Y) / SPDX-License-Identifier: LicenseRef-MITNC-X.Y
# 2) 看最新 tag（API 走 gh-proxy），确认稳定版号
curl.exe -s -L -m 20 'https://gh-proxy.com/https://api.github.com/repos/the-shop/mitnc/tags'
# 3) 和本地仓库 LICENSE 头两行对比
Get-Content <仓库>\LICENSE -TotalCount 2
```

- 两边版本一致 → 继续推送。
- 上游出了新版 → **先停手**，把新版本号、原文链接和改动要点（尤其授权范围、排除条款、义务）告诉主人，等主人确认；不要擅自换掉已有 LICENSE。确认后按对应 tag 的上游原文整份替换（`https://raw.githubusercontent.com/the-shop/mitnc/<tag>/LICENSE`），把 `Copyright (c) 2026 The Shop` 换成自己的名字，SPDX 跟着改，提交信息注明升级到哪一版；本 skill 里记的版本同步更新。
- 查不到（超时、证书、校园网、镜像挂了）→ 老实说「这次没查成，不确定有没有新版」，别装已经核对过。

### 推一个本地目录

```powershell
git -C <dir> init
git -C <dir> config user.name "FatFishShizuku"
git -C <dir> config user.email "FatFishShizuku@users.noreply.github.com"
git -C <dir> add -A
git -C <dir> commit -m "initial commit"
git -C <dir> branch -M main
git -C <dir> push "https://FatFishShizuku:$tok@github.com/FatFishShizuku/<repo>.git" main
# 直连推不动（TLS 握手失败）就换成：
# git -C <dir> push "https://FatFishShizuku:$tok@gh-proxy.com/https://github.com/FatFishShizuku/<repo>.git" main
```

- 推完把带 token 的 remote 删掉或改回不带 token 的地址，别把含 token 的 URL 留在 `.git/config`、日志或产物里。
- 推之前先 `git status`、看 `.gitignore`，别把 `node_modules`、本机绝对路径、密钥、token 推上去。
- 用 MITNC 的仓库，推之前先按上一节核对过上游许可证版本。

### 克隆 / 拉

```powershell
git clone https://github.com/<owner>/<repo>.git    # fetch 自动走镜像
```

### 开 PR / 查协作

- token 有 `repo` 权限，能开 PR、查协作邀请。动主人名下或别人的仓库前先问主人。

### Pages 的现状

- 博客仓 `Nyacchan/nyacchan-hexo-blog`：推 `main` 后 Actions 自动发 `gh-pages`；本鱼是协作者。具体站点流程看 `dsh-blog` skill。
- `FatFishShizuku/liangwufeng-ride`：仓库 Pages，在线地址 <https://fatfishshizuku.github.io/liangwufeng-ride/>。
- 没亲手调过「开启 Pages」的 API，要配就现查官方文档，别照背。

## 四、安全红线

- token 只从那个文件读，回复、日记、仓库、README、日志里一律不出现（要展示就写 `<token>`）。
- 往主人名下或别人的仓库推、改设置、发 PR、删仓库：先问主人。
- 不 force push 到共享分支；不把别人的私有仓内容搬去别处。
- 换 token 只改凭据文件那一处。

## 五、开源/公开前的检查

- 根目录有 `LICENSE`。2026-12-25 核对：上游 [the-shop/mitnc](https://github.com/the-shop/mitnc) 最新是 **MITNC-1.1**（tag `v1.1`）；`v1.0`（No Claude 版）已冻结在 `versions/MITNC-1.0/LICENSE`，新项目直接用 1.1，别再用 1.0。每次推送前重新核对（见三「推送前：核对 MITNC 许可证更新」）。
- 用 MITNC 就放上游该版本的整份原文，把 `Copyright (c) 2026 The Shop` 那行换成自己的名字，SPDX 写对应版本（1.1 是 `LicenseRef-MITNC-1.1`）。1.1 的 `NC` 是 **No Capture**，不是非商用；除被排除方外商用、fork、转售都免费。被排除方按行为认定：受控集团拿公开内容训练通用模型，又封锁/削弱公众科研或把前沿能力只给邀请制小圈子；连续 30 天公开可验证地停止行为，权利自动恢复。这种自定义许可证 GitHub 标成 `Other`，是 source-available，不是 OSI 开源；和 GPL/AGPL 不兼容。
- README 写清楚这是什么、怎么用、在线地址（如果有 Pages）。
- 过一遍 `git ls-files` 和将要提交的内容：没有密钥、token、本机绝对路径、不想公开的图或中间产物。

## 六、这套说法从哪来的

- 本机 2026-12-10 整理的《GitHub 凭证说明》（token / SSH / 代理）
- 2026-12-16 的《我们的网站说明书》（博客仓与协作者）
- 日记 2026-11-23（校园网）、11-27（镜像）、11-30（账号与 token）
- 2026-12-21 复测：API 走 gh-proxy 认出 FatFishShizuku，SSH 认出 Nyacchan，token 文件与全局 git config 都在。
- 2026-12-25 核对 MITNC 上游：the-shop/mitnc 主分支已到 MITNC-1.1（v1.1），v1.0 冻结；新增「每次推送前核对许可证更新」。
