# 使用方法
## prompt
**简易版：**

根据Boltz2 skill，在昇腾上迁移部署Boltz2模型并验证，新创建conda环境Boltz2，在当前目录拉取模型代码，cann的路径在/usr下。

**详细版：**

eg1:

在/home/workspace目录拉取https://github.com/jwohlwend/boltz.git这个模型的代码，根据SKILL，新建一个全新的conda环境（不能克隆现有的环境），完成对这个模型在npu上面的迁移适配，最后执行SKILL内提供的推理命令完成端到端推理。以下可能会对模型迁移有帮助1. cann的安装目录是/usr/local/Ascend/ascend-toolkit，执行source /usr/local/Ascend/ascend-toolkit/set_env.sh来使用npu 2. 如果无法拉取源码或无法安装python包，及时设置镜像源再进行尝试3. 执行推理前建议先检查相应目录有没有需要的权重，如果有可以直接使用，没有则需要重新下载 4. 确保每个步骤都要严格根据SKILL进行，但实际的一些路径需要根据本机情况进行调整。

eg2:

Boltz2的源码已经克隆在/home//workspace/boltz，根据SKILL，新建一个全新的conda环境（不能克隆现有的环境），在新环境内完成对这个模型在npu上面的迁移适配，最后执行SKILL内提供的推理命令完成端到端推理。以下可能会对模型迁移有帮助1.  cann的安装目录是/usr/local/Ascend/ascend-toolkit，执行source /home/Ascend/ascend-toolkit/set_env.sh来使用npu 2. 如果无法安装python包，及时设置镜像源再进行尝试3. 执行推理前建议先检查相应目录有没有需要的权重，如果有可以直接使用，没有则需要重新下载 4. 确保每个步骤都要根据SKILL进行，但实际的一些路径需要根据本机情况进行调整。

## 结果
通过Agent自动部署，自动/手动验证成功
### 自动部署结果
![image1](D:\gitcode_code\AscendSkills\Boltz2\image1.png)


### 后续直接复现可用命令：
```bash
source /usr/local/Ascend/ascend-toolkit/set_env.sh
conda activate Boltz-2-codex
cd /home/workspace/Boltz2/boltz

boltz predict examples/prot_no_msa.yaml \
  --devices 1 \
  --out_dir ./boltz_npu_output_e2e \
  --num_workers 0
```
![image0](D:\gitcode_code\AscendSkills\Boltz2\image0.png)

