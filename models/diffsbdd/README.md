# 使用方法
## prompt:
根据diffsbdd skill，在昇腾上迁移部署DiffSBDD模型并验证，新创建conda环境DiffSBDD，在当前目录拉取模型代码，cann的路径在home下。

## 结果
通过Agent自动部署，自动/手动验证成功

### 手动验证
```bash
conda activate DiffSBDD
set /usr/local/Ascend/ascend-toolkit/set_env.sh
cd DiffSBDD/
python generate_ligands.py checkpoints/crossdocked_fullatom_cond.ckpt --pdbfile example/3rfm.pdb --outfile example/3rfm_mol.sdf --ref_ligand A:330 --n_samples 20
```
![alt text](image.png)