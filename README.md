# error-diagnosis

一个用于**系统化排查报错**并**自动积累个人踩坑库**的 Agent Skill，**Claude Code 和 Codex 都能用**。

## 解决什么问题

排查报错本身不难,难的是三个月后又遇到同一个坑。

人在解决完问题后会迅速忘掉细节,只剩下"我好像见过这个"的模糊感觉,然后重新花一小时把当初的路再走一遍。这个 skill 做两件事:

1. **排查时**:结构化拆解报错,按可能性排序给出根因假设,每个假设配可快速执行的验证方法
2. **解决后**:把这次的环境、根因、解决方案按统一格式追加进踩坑库,下次同类报错先查库再分析

第二点才是核心。少了它,这个 skill 就退化成了普通的"贴报错问 AI"。

## 为什么两边都能用

Claude Code 和 Codex 的 Skill 用的是同一套约定:一个目录里放 `SKILL.md`,frontmatter 写 `name` 和 `description`,正文是纯 markdown 指令。两边都会读 `description` 来**自动判断何时触发**,不需要每次点名调用。所以同一份 `SKILL.md` 可以直接装到任意一边。

## 安装

本仓库根目录就是一个技能目录(`SKILL.md` 在根下),所以把整个仓库 clone 进对应工具的技能目录、并命名为 `error-diagnosis` 即可。

### Claude Code

全局(所有项目可用):

```bash
git clone https://github.com/renyuanhui1/error-diagnosis-skill.git ~/.claude/skills/error-diagnosis
```

或只在某个项目里用,clone 到项目根的 `.claude/skills/error-diagnosis`。

### Codex

全局(所有仓库可用):

```bash
git clone https://github.com/renyuanhui1/error-diagnosis-skill.git ~/.agents/skills/error-diagnosis
```

或只在某个项目里用,clone 到项目根的 `.agents/skills/error-diagnosis`。装好后重启 Codex 会话让它加载;可以用 `/skills` 查看,或用 `$error-diagnosis` 显式调用。

> 只想要单个文件的话,下载 `SKILL.md` 放进上述任一目录(文件夹名保持 `error-diagnosis`)也可以。

## 怎么用

装好之后不需要特意点名,正常描述问题就会触发:

```
这个报错什么意思

Traceback (most recent call last):
  File "train.py", line 47, in <module>
    model.to(device)
RuntimeError: CUDA error: out of memory
```

```
昨天还能跑,今天 import 就报 ModuleNotFoundError,环境没动过啊
```

```
上次那个 WSL2 下面代理连不上的问题,当时是怎么解决的来着
```

第三种是查库场景——库里攒了记录之后,这类问题能秒答。

## 踩坑库

默认存放在 `~/troubleshooting/knowledge-base.md`,第一次使用时自动创建。

如果你的项目里已经有类似的文件(比如根目录下的 `TROUBLESHOOTING.md`),skill 会优先使用已有的那个。

每条记录长这样:

```markdown
## [2026-03-14] pip 装好的包在脚本里 import 不到

**关键词**: `ModuleNotFoundError` `conda` `pip`
**环境**: Ubuntu 22.04 / conda env: research / Python 3.10
**现象**: pip list 里明明有这个包,python 脚本里 import 就报找不到
**根因**: pip 用的是系统 Python,不是当前激活的 conda 环境里的
**解决**: 用 `python -m pip install` 代替裸 `pip install`
**备注**: 试过重装包和清缓存,都没用,方向一开始就错了
```

字段设计的用意:

- **关键词**放最前面,因为下次查库靠它命中,要写具体的报错文本片段而不是"环境问题"这类概括词
- **环境**必须带版本号,同一报错在不同版本下根因可能完全不同
- **根因**和**解决**分开写,只记方法不记原因的话遇到变体问题没法举一反三
- **备注**记那些试过但没用的方案,这部分最省未来时间

## 注意

**别把踩坑库提交到仓库。** 里面是你的真实环境细节。建议在项目里加 `.gitignore`:

```
knowledge-base.md
troubleshooting/
```

写记录时也避开内网 IP、端口、token、路径里的用户名,用占位符代替。需要记住的是问题的结构,不是具体数值。

## License

MIT
