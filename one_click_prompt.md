# 部署到 GitHub 的命令

你的仓库地址：

```bash
https://github.com/yhny9311-bot/chinese-humanizer.git
```

## 方式 1：把本文件夹内容推送到空仓库

在本目录打开终端，执行：

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit: add Chinese humanizer skill"
git remote add origin https://github.com/yhny9311-bot/chinese-humanizer.git
git push -u origin main
```

## 方式 2：如果本地已经 clone 了仓库

```bash
git clone https://github.com/yhny9311-bot/chinese-humanizer.git
cd chinese-humanizer
# 将本压缩包中的所有文件复制到该目录
git add .
git commit -m "Add Chinese humanizer skill"
git push
```

## 方式 3：安装到 Claude skills

```bash
mkdir -p ~/.claude/skills/chinese-humanizer
cp SKILL.md ~/.claude/skills/chinese-humanizer/SKILL.md
```
