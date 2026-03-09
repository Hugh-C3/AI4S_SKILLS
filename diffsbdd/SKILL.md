---
name: diffsbdd-npu-migrate
description: >
  DiffSBDD 昇腾 NPU 迁移 Skill。将 DiffSBDD（基于 PyTorch 的等变扩散模型，
  用于结构化药物设计）从 CUDA 迁移到华为昇腾 NPU（Ascend910 系列）。
  涵盖环境搭建、依赖安装、代码适配及推理验证全流程。
metadata:
  short-description: DiffSBDD 昇腾 NPU 迁移落地手册
  category: NPU-Migration
  tags: [ascend, npu, migration, diffsbdd, drug-design, diffusion, pytorch]
---

# DiffSBDD 昇腾 NPU 迁移 Skill

本 Skill 提供将 DiffSBDD（Structure-based Drug Design with Equivariant Diffusion Models）
从 CUDA 迁移到昇腾 NPU 的完整步骤。

## 前置条件

| 项目 | 要求 |
|------|------|
| 硬件 | Ascend910 系列（至少 1 卡） |
| OS | openEuler / Ubuntu / KylinOS（aarch64 或 x86_64） |
| CANN | ≥ 8.2.RC1 |
| Python | 3.10 |
| PyTorch | 2.1.0 |
| torch_npu | 2.1.0.post8 |
| Conda | 已安装 |

## 迁移流程

### 1. 环境初始化

```bash
# 设置华为镜像源
export PIP_INDEX_URL=https://repo.huaweicloud.com/repository/pypi/simple/

# CANN 环境（根据实际安装路径调整）
source /home/Ascend/ascend-toolkit/set_env.sh

# 指定 NPU 卡
export ASCEND_RT_VISIBLE_DEVICES=0
```

### 2. 克隆代码

```bash
git clone https://github.com/arneschneuing/DiffSBDD.git
cd DiffSBDD
```

### 3. 创建 Conda 环境

DiffSBDD 依赖较多 conda-forge 包（rdkit、openbabel 等），建议基于 conda 创建环境：

```bash
conda create -n diffSBDD-kernerlcat python=3.10 -y
conda activate diffSBDD-kernerlcat

# 安装 conda 包（rdkit、openbabel 等必须通过 conda 安装）
conda install -c conda-forge rdkit=2022.03.2 openbabel=3.1.1 biopython=1.79 -y

# 安装 PyTorch 2.1.0（CPU 版，NPU 通过 torch_npu 提供）
pip install torch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 \
    -i https://repo.huaweicloud.com/repository/pypi/simple/

# 安装 torch_npu
pip install torch_npu==2.1.0.post8 \
    -i https://repo.huaweicloud.com/repository/pypi/simple/

# 安装其他 Python 依赖
pip install pytorch-lightning==1.8.4 wandb==0.13.1 imageio==2.21.2 \
    scipy==1.13.1 networkx==3.3 numpy==1.26.4 pandas==2.2.2 \
    seaborn==0.13.2 torchmetrics==1.4.2 tqdm protobuf==3.20.3 \
    -i https://repo.huaweicloud.com/repository/pypi/simple/

# torch_npu 运行时依赖
pip install decorator attrs psutil absl-py cloudpickle ml-dtypes tornado \
    -i https://repo.huaweicloud.com/repository/pypi/simple/
```

### 3.1 源码编译安装 torch_scatter

DiffSBDD 依赖 `torch_scatter`（PyG 扩展），必须源码编译安装：

```bash
pip install setuptools wheel
export FORCE_CUDA=0
pip install torch_scatter==2.1.2 --no-build-isolation \
    -i https://repo.huaweicloud.com/repository/pypi/simple/
```

若编译失败，可尝试从源码安装：

```bash
git clone https://github.com/rusty1s/pytorch_scatter.git
cd pytorch_scatter
git checkout 2.1.2
export FORCE_CUDA=0
python setup.py install
cd ..
```

### 4. 代码适配

DiffSBDD 的 CUDA 依赖很轻（仅 `torch.cuda.is_available()` 检查），无 `.cu` 文件、
无分布式代码、无 flash_attn 等不兼容库。迁移只需两步：

#### 4.1 自动迁移注入

在所有入口脚本顶部（第 1 行）添加：

```python
import sys, os; sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import torch_npu
from torch_npu.contrib import transfer_to_npu
```

需要修改的入口文件：
- `generate_ligands.py`
- `train.py`
- `test.py`
- `inpaint.py`
- `optimize.py`

`sys.path.insert` 行是**必须的**，用于解决 CANN toolkit 自带的 `analysis` 包
与项目本地 `analysis/` 目录的命名冲突。

#### 4.2 添加 `__init__.py`

CANN toolkit 的 Python site-packages 中包含一个 `analysis` 包，会遮蔽项目本地的
`analysis/` 目录。需在以下目录添加空 `__init__.py` 文件：

```bash
touch analysis/__init__.py
touch analysis/SA_Score/__init__.py
touch equivariant_diffusion/__init__.py
```

#### 4.3 无需手动修改的部分

以下 CUDA 相关代码由 `transfer_to_npu` 自动处理，无需手动修改：
- `torch.cuda.is_available()` → 自动映射到 NPU
- config 中的 `device: 'cuda'` → 自动映射到 NPU
- `accelerator='gpu'` (PyTorch Lightning) → 自动映射
- `model.cuda()` / `.to('cuda')` → 自动映射到 NPU

### 5. 验证

#### 5.1 下载预训练模型

```bash
mkdir -p checkpoints
wget -P checkpoints/ https://zenodo.org/record/8183747/files/crossdocked_fullatom_cond.ckpt
```

#### 5.2 De Novo Design 验证

```bash
source /home/Ascend/ascend-toolkit/set_env.sh
export ASCEND_RT_VISIBLE_DEVICES=0

python generate_ligands.py checkpoints/crossdocked_fullatom_cond.ckpt \
    --pdbfile example/3rfm.pdb \
    --outfile example/3rfm_mol.sdf \
    --ref_ligand A:330 \
    --n_samples 20
```

#### 5.3 验证通过标准

- 程序正常退出（exit code 0），无 NPU 相关报错
- `example/3rfm_mol.sdf` 文件非空，包含有效 SDF 格式分子
- 由于扩散模型含随机采样，逐样本对比无意义，应检查分子有效性（可用 RDKit 加载）

### 6. 其他功能验证（可选）

#### Substructure Inpainting

```bash
python inpaint.py checkpoints/crossdocked_fullatom_cond.ckpt \
    --pdbfile example/3rfm.pdb \
    --ref_ligand A:330 \
    --fix_atoms C1 N6 C5 C12 \
    --outfile example/3rfm_inpaint.sdf \
    --n_samples 20
```

#### Molecular Optimization

```bash
python optimize.py \
    --checkpoint checkpoints/crossdocked_fullatom_cond.ckpt \
    --pdbfile example/5ndu.pdb \
    --ref_ligand example/5ndu_C_8V2.sdf \
    --outfile example/5ndu_opt.sdf
```

## 迁移要点总结

| 项目 | 状态 |
|------|------|
| .cu 文件 | 无 |
| CUDA 特有 API | 仅 `torch.cuda.is_available()`，自动迁移覆盖 |
| 分布式 | 无 DataParallel / nccl 依赖 |
| 第三方不兼容库 | 无 flash_attn / xformers / triton |
| PyG 扩展 | `torch_scatter` 需源码编译（FORCE_CUDA=0） |
| 命名冲突 | CANN `analysis` 包需通过 `__init__.py` + `sys.path` 解决 |
| 配置文件 | `device: 'cuda'` 由 transfer_to_npu 自动处理 |
