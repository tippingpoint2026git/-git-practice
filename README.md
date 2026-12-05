# Git 入门练习（视频学习笔记）

来源：B 站《给傻子的Git教程》（UP：HDAlex_John，BV1Hkr7YYEh8，约 39 分 32 秒）

## 视频章节

| 时间段 | 章节 | 要点 |
| --- | --- | --- |
| 00:00–01:23 | git 概念 | Git 是分布式版本控制工具；区分工作区、暂存区、本地仓库、远程仓库 |
| 01:23–03:43 | git 安装 | 从 git-scm.com 下载安装；安装后在终端验证 `git --version` |
| 03:43–16:03 | 配置 | 设置提交身份 `user.name` / `user.email`，这是每次 commit 的署名 |
| 16:03–18:17 | git 本地提交 | `init` → `add` → `commit` → `status` / `log` |
| 18:17–37:28 | github 远程提交 | 创建远程仓库，`remote add`，`push`，后续 `pull` 同步 |
| 37:28–39:31 | 总结 | 日常闭环：修改 → add → commit → push |

## 本机环境

- 安装包：`D:\Git-2.56.1.2-64-bit.exe`（Git for Windows 2.56.1.2 64 位，SHA256 `4666C08263A3D9E2B2631CC27A4B4B4FAC67CE9815470B8FE10219DC09BD8B1F`，数字签名有效）
- 当前使用：Git 2.55.0.windows.3（安装包静默安装被本机安全策略拦截，未执行；如需 2.56.1.2 请手动以管理员身份运行安装包）

## 已完成的全局配置

```bash
git config --global user.name "tippingpoint2026"
git config --global user.email "tippingpoint2026@qq.com"
git config --global init.defaultBranch main
git config --global core.quotepath false
```

查看配置：`git config --global --list`

## 本地提交流程

```bash
git init                 # 初始化仓库
git status               # 查看工作区状态
git add README.md        # 把文件加入暂存区
git commit -m "说明"     # 提交到本地仓库
git log --oneline        # 查看提交历史
```

## 后续：GitHub 远程提交（待账号登录）

```bash
git remote add origin <仓库地址>
git branch -M main
git push -u origin main
```

这一步需要 GitHub 账号凭据（浏览器登录或个人访问令牌），当前环境没有已登录凭据，所以留待你本人操作。

## 常用命令速查

- `git status`：看哪些文件改了、哪些已暂存
- `git diff`：看未暂存的改动
- `git add .`：暂存全部改动
- `git commit -am "msg"`：跳过 add 直接提交已跟踪文件
- `git log --oneline --graph`：图形化历史
- `git pull`：拉取远程更新
