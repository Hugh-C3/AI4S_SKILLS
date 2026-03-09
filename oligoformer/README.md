# 使用方法
## prompt:
根据oligoformer skill，在昇腾上迁移部署oligoformer模型并验证，新创建conda环境oligoformer，在当前目录拉取模型代码，cann的路径在home下。

## 结果
通过Agent自动部署，自动/手动验证成功
### 自动部署结果
![alt text](image.png)


### 后续直接复现可用命令：
```bash
cd /home/show/OligoFormer
source /home/Ascend/ascend-toolkit/set_env.sh
source /root/anaconda3/etc/profile.d/conda.sh
conda activate oligoformer
export ASCEND_RT_VISIBLE_DEVICES=0
python scripts/main.py --infer 1 -i1 data/example.fa
```
![alt text](image-1.png)

