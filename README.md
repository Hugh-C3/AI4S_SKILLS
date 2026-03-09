# Ascend Skills

基于AI4S模型在华为昇腾 NPU 上的迁移步骤，以 Skill 形式承载，支持 Claude Code、OpenCode、Cursor、Trae、Codex 等多种 AI 编程工具，AI Agent通过skill可以直接在环境中部署模型。

---

# 手动安装

手动复制 Skill 文件：

**方式一：项目级安装**（推荐）

将 Skill 复制到项目根目录的 `.agents/skills/` 下：

```bash
# 克隆仓库
git clone https://gitcode.com/AI4Science/AscendSkills.git

# 复制需要的 Skill 到项目目录
cp -r skills/folder your-project/.agents/skills/
```

**方式二：全局安装**

将 Skill 复制到对应 AI Agent的全局 Skills 目录。各平台安装位置请参考官方文档：

| 平台 | 文档链接 |
|------|--------|
| OpenCode | https://opencode.ai/docs/zh-cn/skills/ |
| Cursor | https://cursor.com/cn/docs/context/skills |
| Claude Code | https://code.claude.com/docs/zh-CN/skills |
| Trae | https://docs.trae.cn/ide/skills |
| Codex | https://developers.openai.com/codex/skills |

## Skill 工作原理

Skills 采用渐进式披露策略，以高效管理上下文：

1. 发现阶段：仅加载 name 和 description（约100个tokens），提供基本信息。

2. 激活阶段：当技能被触发时，加载完整的 SKILL.md 内容，提供详细说明。

3. 按需加载：在需要时，动态加载 references/ 和 scripts/ 中的详细文档。

这一设计避免了将无关信息占满上下文窗口，同时确保在需要时能够获取完整的技能知识。

---