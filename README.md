# AscendSkills

基于AI4S模型在华为昇腾 NPU 上的迁移步骤，以 Skill 形式，支持 Claude Code、OpenCode、Cursor、Trae、Codex 等多种 AI 编程工具.

---

## 仓库内容

- `ai4s-main/`：AI for Science 总入口，负责模型路由与任务分流
- `ai4s-profiling/`：Profiling 采集与预检
- `models/*`：模型专属迁移与复现 skill
- `tf-framework/*`：TensorFlow 社区版部署与 TF→PyTorch 迁移路线
- `scripts/validate_skills.py`：SKILL frontmatter 与命名校验
- `.claude-plugin/marketplace.json`：插件注册表

## 安装

### 项目级安装

将整套 AI for Science skill 目录复制到项目根目录的 `.agents/skills/` 下：

```bash
git clone <your-ascendskills-repo>
cp -r AscendSkills/ai4s-main AscendSkills/ai4s-profiling \
    AscendSkills/models AscendSkills/tf-framework \
    your-project/.agents/skills/
```

### 只安装单个子 skill

```bash
cp -r AscendSkills/models/boltz2 your-project/.agents/skills/
```

## Skill 列表

| Skill | 类别 | 描述 |
|-------|------|------|
| [ai-for-science](ai4s-main/SKILL.md) | 开发 | AI for Science 总入口：负责 Profiling 采集、模型迁移、TensorFlow/Keras 路线选择，并分流到对应子 skill。 |
| [ai4s-profiling](ai4s-profiling/SKILL.md) | 分析 | Profiling 采集、环境预检与分析前检查清单。 |
| [ai4s-basic](models/ai4s-basic/SKILL.md) | 开发 | 未沉淀模型的通用昇腾迁移流程。 |
| [boltz2](models/boltz2/SKILL.md) | 开发 | Boltz2 蛋白结构预测迁移与复现。 |
| [boltzgen](models/boltzgen/SKILL.md) | 开发 | BoltzGen 生成式蛋白设计迁移。 |
| [deepfri](models/deepfri/SKILL.md) | 开发 | DeepFRI 的 TF→PyTorch 改写与 NPU 验证。 |
| [deepfri-tf-npu](models/deepfri-tf-npu/SKILL.md) | 开发 | DeepFRI 保留 TensorFlow 运行时的 NPU 适配。 |
| [diffsbdd](models/diffsbdd/SKILL.md) | 开发 | DiffSBDD 扩散药物设计模型迁移。 |
| [generator](models/generator/SKILL.md) | 开发 | GENERator DNA 序列生成模型迁移。 |
| [goedel-prover](models/goedel-prover/SKILL.md) | 开发 | Goedel-Prover 的 vLLM + Lean 4 昇腾迁移。 |
| [oligoformer](models/oligoformer/SKILL.md) | 开发 | OligoFormer 与 RNA-FM 依赖适配。 |
| [proteinbert](models/proteinbert/SKILL.md) | 开发 | ProteinBERT 权重转换、embedding 与微调。 |
| [ascend-tf-community](tf-framework/ascend-tf-community/SKILL.md) | 开发 | TensorFlow 社区版在 Ascend 上的环境与构建指南。 |
| [tf-to-pytorch](tf-framework/tf-to-pytorch/SKILL.md) | 开发 | TensorFlow/Keras 项目向 PyTorch + torch_npu 的迁移方法。 |

## 目录结构

```text
AscendSkills/
├── ai4s-main/
├── ai4s-profiling/
├── models/
└── tf-framework/
├── scripts/validate_skills.py
├── .claude-plugin/marketplace.json
└── AGENTS.md
```

## 校验

```bash
python3 scripts/validate_skills.py
```

GitHub Actions 工作流位于 `.github/workflows/validate-skills.yml`。
