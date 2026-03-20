# 使用方法
## prompt:
根据GENERator skill，在昇腾上迁移部署GENERator模型并验证，新创建conda环境GENERator，在当前目录拉取模型代码，cann的路径在home下。

## 结果
通过Agent自动部署，自动/手动验证成功

### 手动验证
```bash
  source /usr/local/Ascend/ascend-toolkit/set_env.sh
  conda activate GENERator
  ASCEND_RT_VISIBLE_DEVICES=0 python src/tasks/downstream/sequence_recovery.py --bf16
```
验证截图
![alt text](image.png)