# AscendSkills

面向 AI4S 模型在华为昇腾 NPU 上的精度对齐、迁移、性能分析与调优能力集合，以 Skill 形式支持 Claude Code、OpenCode、Cursor、Trae、Codex 等多种 AI 编程工具。

---

## 仓库内容

- `ai4s-main/`：AI for Science 总入口，负责模型路由与任务分流
- `ai4s-precision-alignment/`：训练、推理与 dump 精度对齐
- `ai4s-profiling/`：Profiling 采集与预检
- `ai4s-perf-tuning/`：通用性能调优（调度优化、OS 优化、编译优化）
- `models/*`：模型专属迁移与复现 skill
- `tf-framework/*`：TensorFlow 社区版部署与 TF→PyTorch 迁移路线
- `.claude-plugin/marketplace.json`：唯一的 skill 注册表与加载清单

## 安装

### 项目级安装

将整套 AI for Science skill 目录复制到项目根目录的 `.agents/skills/` 下：

```bash
git clone <your-ascendskills-repo>
cp -r AscendSkills/ai4s-main AscendSkills/ai4s-precision-alignment \
    AscendSkills/ai4s-profiling AscendSkills/ai4s-perf-tuning \
    AscendSkills/models AscendSkills/tf-framework \
    your-project/.agents/skills/
```

### 只安装单个子 skill

```bash
cp -r AscendSkills/models/boltz2 your-project/.agents/skills/
```

## 技能组织

- 入口与路由：[`ai4s-main/SKILL.md`](ai4s-main/SKILL.md)
- 精度对齐：[`ai4s-precision-alignment/SKILL.md`](ai4s-precision-alignment/SKILL.md)
- Profiling：[`ai4s-profiling/SKILL.md`](ai4s-profiling/SKILL.md)
- 性能调优：[`ai4s-perf-tuning/SKILL.md`](ai4s-perf-tuning/SKILL.md)
- 模型专属技能：查看 [`models/`](models)
- TensorFlow 路线技能：查看 [`tf-framework/`](tf-framework)
- 完整 skill 清单、注册路径和加载顺序以 [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) 为准

## 目录结构

```text
AscendSkills/
├── ai4s-main/
├── ai4s-precision-alignment/
├── ai4s-profiling/
├── ai4s-perf-tuning/
├── models/
├── tf-framework/
└── .claude-plugin/marketplace.json
```

## 校验

提交前建议至少检查以下内容：

- `SKILL.md` frontmatter 必填字段、命名前缀与描述长度
- 仓库内 Markdown 相对链接有效性
- `.claude-plugin/marketplace.json` 中注册的 skill 列表、路径与顺序准确
- `README.md` 中的入口说明、安装命令与实际目录一致

当前仓库不绑定特定托管平台的校验方式；如果后续需要接入 GitCode 流水线，可以基于以上规则自行配置。
