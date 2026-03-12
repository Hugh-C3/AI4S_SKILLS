# 使用方法
## prompt
**简易版：**

根据Boltzgen skill，在昇腾上迁移部署Boltzgen模型并验证，新创建conda环境Boltzgen，在当前目录拉取模型代码，cann的路径在/usr下。

**详细版：**

eg1:

在/home/workspace目录拉取https://github.com/HannesStark/boltzgen.git这个模型的代码，根据SKILL，新建一个全新的conda环境（不能克隆现有的环境），完成对这个模型在npu上面的迁移适配，最后执行SKILL内提供的推理命令完成端到端推理。以下可能会对模型迁移有帮助1. cann的安装目录是/usr/local/Ascend/ascend-toolkit，执行source /usr/local/Ascend/ascend-toolkit/set_env.sh来使用npu 2. 如果无法拉取源码或无法安装python包，及时设置镜像源再进行尝试3. 执行推理前建议先检查相应目录有没有需要的权重，如果有可以直接使用，没有则需要重新下载 4. 确保每个步骤都要严格根据SKILL进行，但实际的一些路径需要根据本机情况进行调整。

eg2:

Boltzgen的源码已经克隆在/home//workspace/boltzgen，根据SKILL，新建一个全新的conda环境（不能克隆现有的环境），在新环境内完成对这个模型在npu上面的迁移适配，最后执行SKILL内提供的推理命令完成端到端推理。以下可能会对模型迁移有帮助1.  cann的安装目录是/usr/local/Ascend/ascend-toolkit，执行source /home/Ascend/ascend-toolkit/set_env.sh来使用npu 2. 如果无法安装python包，及时设置镜像源再进行尝试3. 执行推理前建议先检查相应目录有没有需要的权重，如果有可以直接使用，没有则需要重新下载 4. 确保每个步骤都要根据SKILL进行，但实际的一些路径需要根据本机情况进行调整。

## 结果
通过Agent自动部署，自动/手动验证成功
### 自动部署结果
![image0](D:\gitcode_code\AscendSkills\boltzgen\image0.png)


### 后续直接复现可用命令：
```bash
conda activate boltzgen_npu
source /usr/local/Ascend/ascend-toolkit/set_env.sh
cd /home/workspace/boltzgen

boltzgen run example/vanilla_protein/1g13prot.yaml \
  --output workbench/test_run \
  --protocol protein-anything \
  --num_designs 100 \
  --budget 5 \
  --devices 1 \
  --num_workers 0
```
![image1](D:\gitcode_code\AscendSkills\boltzgen\image1.png)

