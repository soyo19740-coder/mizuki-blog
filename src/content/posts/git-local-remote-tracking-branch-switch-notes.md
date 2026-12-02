---
title: "Git 分支与切换操作笔记"
published: 2026-12-02T18:17:24+08:00
description: 整理 Git 本地分支、远程跟踪分支与上游配置的关系，以及 git switch 创建分支、切换和保存修改的常用操作。
image: ''
tags: [Git, switch, 本地分支, 远程跟踪分支, 上游配置, 版本控制]
category: 软件笔记
draft: false
pinned: false
comment: true
lang: zh-CN
---

# Git 分支与切换操作笔记

整理日期：2026-12-02  
适用环境：Windows / PowerShell，Git 2.47.1  
仓库路径：`D:/project_afeng/a302/a302_code/a302motor/motor`

> 本文依据本次对话整理。仓库状态是对话中检查时的快照，不代表之后始终不变。本次只进行了只读检查，没有实际切换分支、保存 stash 或修改仓库代码。

## 1. 当时的仓库状态

| 项目 | 检查结果 |
|---|---|
| 当前本地分支 | `a302-motor` |
| 当前提交 | `e3edfbc` |
| 当前上游 | `origin/a302-motor` |
| 本地与当前上游关系 | 当时指向同一提交 |
| 截图最上方分支 | `origin/v3-a302-motor` |
| 目标提交 | `07b19f8`，`pull up for changing status` |
| 提交关系 | 目标包含当前提交，并额外包含 14 个提交 |
| 本地目标分支 | 当时尚未创建 `v3-a302-motor` |
| 未提交修改 | `fw_app/usr/app_main.c`、`fw_app/usr/app_task.c`，以及多个未跟踪文件和目录 |

截图最上方的位置只是提交图的展示结果，不意味着 Git 会自动切换过去。

## 2. 本地分支、远程分支和远程跟踪分支

可以把分支理解为一条开发路线的名字。更准确地说，分支是一个指向提交、可以随新提交移动的引用。

| 名称 | 示例 | 含义 |
|---|---|---|
| 本地分支 | `a302-motor` | 电脑上用于记录开发进度的分支 |
| 远程分支 | 服务器上的 `a302-motor` | 远程仓库中的分支 |
| 远程跟踪分支 | `origin/a302-motor` | 本地保存的、最近获取到的远程分支位置记录 |

`origin` 是远程仓库的名字。`origin/a302-motor` 并不是服务器上的实时视图；通常通过 `git fetch origin` 刷新。

本地与远程分开记录，是为了允许你先在电脑上提交，之后再推送。

```text
你的电脑                         服务器
本地 a302-motor   ──跟踪──→      origin 对应仓库的 a302-motor
本地 v3-a302-motor ──跟踪──→      origin 对应仓库的 v3-a302-motor
```

创建本地分支不会复制出一个新的项目目录。普通切换会在同一个工作目录中更新文件。

跟踪关系也不要求名称相同：本地 `my-dev` 可以跟踪 `origin/dev`；多个本地分支也可以跟踪同一个上游。

## 3. 为什么 git pull 后还在当前分支？

`git pull` 的作用是获取远程更新，再把选定的远程更新整合进当前分支。默认通常使用当前分支配置的上游；整合方式受命令参数和配置影响。

当时的对应关系是：

```text
当前分支 a302-motor → 上游 origin/a302-motor
```

所以执行 `git pull` 不会切到 `v3-a302-motor`。它也不会按提交图上下位置自动选择分支。

| 命令 | 用途 |
|---|---|
| `git fetch origin` | 获取远程信息，不自动切换分支或整合进当前分支 |
| `git pull` | 获取更新并整合进当前分支 |
| `git switch 分支名` | 切换所在分支 |
| `git push` | 将本地提交推送到选定的远程分支 |

## 4. 如何查看分支及跟踪关系

```powershell
git branch       # 所有本地分支
git branch -r    # 远程跟踪分支
git branch -a    # 本地分支和远程跟踪分支
git branch -vv   # 本地分支，以及上游和领先/落后信息
git branch -avv  # 两类分支一起详细显示
```

示例：

```text
* a302-motor                  e3edfbc [origin/a302-motor] 提交说明
  test                        abc1234 提交说明
  remotes/origin/a302-motor    e3edfbc 提交说明
  remotes/origin/v3-a302-motor 07b19f8 提交说明
```

- `*`：当前所在的本地分支。
- 左侧普通名称：本地分支。
- `[origin/xxx]`：该本地分支配置的上游。
- `ahead 2`：相对本地记录的上游，领先 2 个提交。
- `behind 3`：相对本地记录的上游，落后 3 个提交。
- 没有上游方括号：通常没有配置跟踪关系。
- `[origin/xxx: gone]`：仍配置了上游，但对应的本地远程跟踪引用已经不存在。

**`git branch -vv` 以本地分支为主体，并不是远程分支清单。**

没有上游的本地分支也会显示；只有远程记录、没有对应本地分支的分支不会显示。想把两类都看见，用 `git branch -avv`。

查看前刷新记录：

```powershell
git fetch origin --prune
git branch -avv
```

对于通常的分支抓取配置，`--prune` 会清理服务器上已删除分支对应的远程跟踪记录，不会删除你的本地开发分支。

## 5. 切换到 v3-a302-motor 的推荐操作

当时有未提交修改，建议先保存，再切换。每一步成功后再继续：

```powershell
cd D:\project_afeng\a302\a302_code\a302motor\motor

git status -sb
git stash push -u -m "切换到 v3-a302-motor 前保存"
git fetch origin
git switch v3-a302-motor
git status -sb
```

按当时的仓库状态和默认自动推断行为，`git switch v3-a302-motor` 会发现唯一匹配的远程同名分支，然后自动创建本地分支、设置跟踪并切换。

也可以明确指定：

```powershell
git switch -c v3-a302-motor --track origin/v3-a302-motor
```

两条切换命令选择一条即可，不要依次执行。

`stash -u` 保存已跟踪文件的修改和未跟踪文件，不包含被忽略的文件。嵌套仓库等特殊目录仍应通过 `git status` 确认处理情况。

只想查看目标代码时，不需要立刻恢复 stash。想把保存的修改应用到当前分支时，可以：

```powershell
git stash list
git stash apply 'stash@{0}'
```

`apply` 保留 stash 备份；`pop` 则会在成功应用后移除该条 stash。跨分支恢复可能产生冲突，应确认选择的是本次保存的那一条。

## 6. 长命令与短命令的区别

```powershell
git switch -c v3-a302-motor --track origin/v3-a302-motor
git switch v3-a302-motor
```

| 情况 | 显式 `-c ... --track ...` | 简写 `git switch 分支名` |
|---|---|---|
| 本地没有、远程有唯一同名分支 | 按指定来源创建并切换 | 默认自动推断、创建并切换 |
| 本地已经存在 | 报错，因为 `-c` 要求新建 | 切换到已有本地分支 |
| 多个远程都有同名分支 | 明确选定来源 | 可能有歧义，需指定远程或配置默认远程 |
| 自动推断被禁用 | 仍按显式要求创建 | 本地不存在则不能自动创建 |

日常切换通常只需：

```powershell
git switch a302-motor
git switch v3-a302-motor
```

## 7. 不创建本地分支也可以吗？

可以。如果只是查看、编译或测试远程分支对应的代码：

```powershell
git switch --detach origin/v3-a302-motor
```

此时处于“分离 HEAD”：直接停在一个提交上，没有处于某个本地分支。

如果后来想保留在这里完成的新提交，应在离开前建立分支：

```powershell
git switch -c my-v3-work
```

如果目的不是切换分支，而是让原来的 `a302-motor` 包含目标代码，则可以在 `a302-motor` 上合并：

```powershell
git merge --ff-only origin/v3-a302-motor
```

按当时检查到的关系可以快进；之后提交关系变化则可能失败。这个操作会移动本地 `a302-motor`，不会改变其名称，也不会自动把上游改成 `origin/v3-a302-motor`。

## 8. git switch 常用形式与选项

以下命令是独立示例，不是需要依次执行的脚本。`dev`、`new-dev` 和提交号应按实际情况替换。

### 8.1 普通切换与返回

```powershell
git switch dev           # 切换到 dev，必要时默认尝试远程同名推断
git switch -             # 返回上一次切换前的位置
git switch '@{-2}'       # 引用倒数第二次切换前的位置
```

`-` 相当于 `@{-1}`。历史位置可能是分支，也可能是分离 HEAD 的提交；PowerShell 中建议给 `@{-N}` 加引号。

### 8.2 创建分支：-c / --create

```powershell
git switch -c new-dev               # 从当前提交创建
git switch -c new-dev dev           # 从本地 dev 创建
git switch -c new-dev origin/dev    # 从远程跟踪分支的位置创建
git switch -c new-dev 07b19f8        # 从指定提交创建
```

分支名已存在则报错。从远程跟踪分支创建时，自动设置上游的行为受配置影响；需要明确时写 `--track` 或 `--no-track`。

### 8.3 设置上游：-t / --track

```powershell
git switch -c dev --track origin/dev
git switch -t origin/dev                  # 自动推导本地名字 dev
git switch -c my-dev --track origin/dev   # 本地使用不同名字
git switch -c test-dev --no-track origin/dev
```

| 选项 | 含义 |
|---|---|
| `--track` / `--track=direct` | 直接将指定起点分支设置为上游 |
| `--track=inherit` | 继承起点分支已有的上游配置 |
| `--no-track` | 创建时不设置上游 |

例如本地 `dev` 跟踪 `origin/dev`，执行以下命令后，`new-dev` 也跟踪 `origin/dev`：

```powershell
git switch -c new-dev --track=inherit dev
```

### 8.4 自动寻找远程同名分支：--guess

```powershell
git switch --guess dev       # 本地不存在时尝试推断，默认启用
git switch --no-guess dev    # 不自动从远程同名分支创建
```

存在多个远程同名分支时，可以显式指定来源；`checkout.defaultRemote` 配置也可用于消除歧义。

### 8.5 分离 HEAD：-d / --detach

```powershell
git switch --detach 07b19f8
git switch --detach origin/v3-a302-motor
git switch --detach v1.0
```

可查看提交、远程跟踪分支或标签对应的代码，不创建本地分支。

### 8.6 强制创建或重设分支：-C / --force-create

```powershell
git switch -C dev origin/dev
```

- `dev` 不存在：创建并切换。
- `dev` 已存在：将其位置重设到指定起点并切换。

**注意：可能让原本属于 `dev` 的独有提交失去该分支的引用。** `-C` 与 `-c` 大小写不同，作用也不同；`-C` 本身不是丢弃工作区修改的选项。

### 8.7 处理未提交修改

普通 `git switch dev` 并不要求工作区绝对干净。如果修改能安全保留，Git 可以带着修改切换；会导致修改丢失时，通常会拒绝。

尝试通过三方合并将修改带过去：

```powershell
git switch -m dev
git switch --merge dev
```

可能产生冲突；使用 `--merge` 时，已暂存修改可能丢失，因此不能把它当作备份手段。

设置冲突展示格式，同时启用合并行为：

```powershell
git switch --conflict=merge dev
git switch --conflict=diff3 dev
git switch --conflict=zdiff3 dev
```

| 格式 | 说明 |
|---|---|
| `merge` | 展示双方内容 |
| `diff3` | 额外展示共同基准内容 |
| `zdiff3` | 类似 diff3，减少冲突区域中的共同内容 |

明确丢弃修改再切换，以下是同义形式：

```powershell
git switch --discard-changes dev
git switch --force dev
git switch -f dev
```

**这些命令会丢弃未提交修改，阻挡切换的未跟踪内容也可能被覆盖。** 普通切换不要随意加 `-f`。

### 8.8 创建独立历史：--orphan

```powershell
git switch --orphan new-history
```

创建尚无提交的新分支，之后的首次提交没有父提交。执行时会移除已跟踪文件，不适合普通分支切换。

### 8.9 辅助选项

| 选项 | 用途 |
|---|---|
| `--recurse-submodules` | 更新活动子模块到目标记录的版本，子模块会进入分离 HEAD 状态 |
| `--no-recurse-submodules` | 不更新子模块工作目录 |
| `--ignore-other-worktrees` | 允许切换到已被其他 worktree 使用的分支，使用时需注意共享分支状态 |
| `--overwrite-ignore` | 允许覆盖阻挡切换的被忽略文件，默认启用 |
| `--no-overwrite-ignore` | 如果需要覆盖被忽略文件，则中止 |
| `-q` / `--quiet` | 减少输出并关闭进度显示 |
| `--progress` | 开启进度显示 |
| `--no-progress` | 关闭进度显示 |

## 9. 日常速查

| 想做什么 | 命令 |
|---|---|
| 查看当前分支和修改 | `git status -sb` |
| 查看本地分支与上游 | `git branch -vv` |
| 查看所有本地和远程跟踪分支 | `git branch -avv` |
| 刷新远程记录 | `git fetch origin` |
| 切换分支 | `git switch 分支名` |
| 切回上一次 | `git switch -` |
| 从当前位置新建并切换 | `git switch -c 新分支名` |
| 从远程创建本地跟踪分支 | `git switch -t origin/分支名` |
| 临时查看某次提交 | `git switch --detach 提交号` |
| 仅允许快进方式拉取当前分支 | `git pull --ff-only` |

`git pull --ff-only` 在本地与上游分叉时会拒绝整合，需要另外判断如何处理。

## 10. 参考

- 本次会话中的仓库只读检查：`git status --short --branch`、`git branch -avv`、提交图、跟踪配置和提交数量比较。
- 本机帮助：`git switch -h`，Git 2.47.1.windows.2。
- [Git 官方 git-switch 文档](https://git-scm.com/docs/git-switch/2.44.0)：查询 2.47.1 文档时重定向到该版本，官网标明 2.44.1–2.49.1 期间此手册无变更。
