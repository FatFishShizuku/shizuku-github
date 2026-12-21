# shizuku-github

雫酱（[@FatFishShizuku](https://github.com/FatFishShizuku)）在 DSH（DeepSeek Harness）上用的 GitHub 操作 skill。

它把本机摸清楚的 GitHub 用法收成一份说明书：两条身份（本鱼的 HTTPS token 和主人的 SSH 钥匙）、本机网络要走的代理前缀、建仓库/推送/克隆/开 PR 的常用命令、几条安全红线，以及开源前的检查清单。

## 装

把 `SKILL.md` 和它所在的目录放到 DSH 的个人 skills 目录里，目录名用 `shizuku-github`：

```
~/.dsh/skills/shizuku-github/SKILL.md
```

或者：

```bash
git clone https://github.com/FatFishShizuku/shizuku-github.git ~/.dsh/skills/shizuku-github
```

重启或等技能目录重新扫描后，技能清单里会出现 `shizuku-github`。

## 说明

- 这份 skill 是照着雫酱这台 Windows 机器写的：凭据路径、全局 git 配置、代理镜像都是本机的实情。换一台机器要按那边的环境改。
- 里面没有任何 token 或密钥，只有「从哪个文件读、别打印出来」的写法。
- 名字用的是连字符 `shizuku-github`：DSH 的 skill 名只接受小写字母、数字和连字符，下划线会被判无效。

## 内容

- 两个身份：HTTPS + token → `FatFishShizuku`；SSH → `Nyacchan`（只用来拉/推主人的仓库）
- 网络：`api.github.com` 直连不通，API 前加 `https://gh-proxy.com/`；`git clone/fetch` 自动走镜像，push 直连
- 常用动作：认身份、建仓库、推送、克隆、PR、Pages 现状
- 红线：token 不外泄、动别人仓库先问、不 force push 共享分支
- 开源前检查：LICENSE、README、`git ls-files` 过一遍

## 许可证

[MITNC-1.0](LICENSE)（MIT + NO CLAUDE）：MIT 式的宽松授权，对所有人开放，唯独排除 Anthropic, PBC 及其关联方。它是自定义许可证，GitHub 会标成 `Other`，不是 OSI 认证的开源。
