---
name: tf-to-pytorch
description: >
  Convert TensorFlow/Keras models to PyTorch with verified numerical accuracy.
  Use this skill whenever the user wants to: migrate a TF model to PyTorch,
  convert Keras weights to PyTorch, port TensorFlow code to PyTorch,
  rewrite a TF model in PyTorch, or verify TF-to-PyTorch conversion accuracy.
  Also triggered by: framework migration, TF weight conversion, cross-framework
  porting, model reimplementation, or deploying TF models on platforms that
  only support PyTorch (e.g. Ascend NPU with torch_npu).
---

# TensorFlow/Keras to PyTorch Conversion

A systematic approach to converting TF/Keras models to PyTorch with
numerical precision verification. Derived from real production experience
converting ProteinBERT (6-layer attention model, 16M params, 145 weight arrays).

## When to Use

- Target platform has no TF support (e.g. Ascend NPU with torch_npu)
- Need PyTorch ecosystem features (torchscript, ONNX, distributed)
- Migrating research code from TF to PyTorch for maintenance
- Converting pretrained TF weights to PyTorch format

## Conversion Workflow

```
1. Analyze TF model    → Map every layer, activation, parameter shape
2. Rewrite in PyTorch  → Create equivalent nn.Module hierarchy
3. Convert weights     → Map TF arrays to PyTorch state_dict
4. Verify layer-by-layer → Compare intermediate outputs at every layer
5. Fix discrepancies   → Address framework-specific differences
6. End-to-end validate → Compare final outputs, run downstream tasks
```

## Step 1: Analyze the TF Model

Before writing any PyTorch code, fully understand the TF model:

```python
# Print all layers and shapes
for layer in model.layers:
    print(f"{layer.name:40s} type={type(layer).__name__:25s} output_shape={layer.output_shape}")

# Print all weight shapes and names
for i, var in enumerate(model.variables):
    print(f"[{i:3d}] {var.name:50s} shape={var.shape}")
```

Key things to document:
- Layer names and their order (may differ from code order)
- Weight shapes and dtypes
- Activation functions used (and whether they're fused into layers)
- Custom layers (especially attention mechanisms)
- Default hyperparameters (epsilon, momentum, etc.)

## Step 2: Layer-by-Layer Conversion Rules

### Dense / Linear

| Property | TF/Keras | PyTorch |
|----------|----------|--------|
| Class | `keras.layers.Dense` | `nn.Linear` |
| Kernel shape | `(in_features, out_features)` | `(out_features, in_features)` |
| Activation | Fused: `Dense(n, activation='gelu')` | Separate: `nn.Linear(n)` + `F.gelu()` |
| Weight conversion | `kernel` | `.weight = kernel.T` ← **must transpose** |
| Bias conversion | `bias` | `.bias = bias` (direct copy) |

### Embedding

| Property | TF/Keras | PyTorch |
|----------|----------|--------|
| Class | `keras.layers.Embedding` | `nn.Embedding` |
| Weight shape | `(vocab_size, embed_dim)` | `(vocab_size, embed_dim)` |
| Weight conversion | `embeddings` | `.weight = embeddings` (direct copy, **no transpose**) |

### Conv1D

| Property | TF/Keras | PyTorch |
|----------|----------|--------|
| Class | `keras.layers.Conv1D` | `nn.Conv1d` |
| Input format | `(batch, length, channels)` | `(batch, channels, length)` |
| Kernel shape | `(kernel_size, in_ch, out_ch)` | `(out_ch, in_ch, kernel_size)` |
| Weight conversion | `kernel` | `.weight = np.transpose(kernel, (2,1,0))` |
| Padding "same" | Built-in, may use asymmetric padding | `padding='same'` (PyTorch 1.9+) |

**Important**: When using Conv1d in PyTorch, transpose the input before and after:
```python
# TF: hidden_seq shape (batch, length, channels) - Conv1D operates directly
# PyTorch:
seq_t = hidden_seq.transpose(1, 2)        # (batch, channels, length)
out = F.gelu(self.conv(seq_t)).transpose(1, 2)  # back to (batch, length, channels)
```

### LayerNormalization / LayerNorm

| Property | TF/Keras | PyTorch |
|----------|----------|--------|
| Class | `keras.layers.LayerNormalization` | `nn.LayerNorm` |
| **Default epsilon** | **1e-3 (0.001)** | **1e-5 (0.00001)** |
| Weight names | `gamma`, `beta` | `weight`, `bias` |
| Weight conversion | Direct copy | Direct copy |

> **⚠️ CRITICAL**: Always set `nn.LayerNorm(dim, eps=1e-3)` to match TF default.
> This 100x epsilon difference propagates through deep networks and causes
> massive numerical divergence. This is the #1 most common silent bug.

### GELU Activation

| Property | TF/Keras (>=2.4) | PyTorch |
|----------|-----------------|--------|
| Default | Exact: `x * Φ(x)` | Exact: `x * Φ(x)` |
| Approximate | N/A | `F.gelu(x, approximate="tanh")` |
| Match? | ✅ Both use exact by default | Use `F.gelu()` without approximate |

## Step 3: K.dot and High-Dimensional Tensor Operations

This is the **most dangerous** part of conversion. TF's `K.dot` has different
semantics than any single PyTorch operation.

### K.dot Behavior

`K.dot(A, B)` contracts **A's last dimension** with **B's second-to-last dimension**
(standard matrix multiplication semantics, generalized to higher dimensions).

```python
# Example: K.dot(S, W) where S:(batch, length, d_in), W:(n_heads, d_in, d_out)
# Contracts S[..., d_in] with W[..., d_in, :] -> result: (batch, length, n_heads, d_out)
```

### ⚠️ Common einsum Mistakes

```python
# W shape: (n_heads, d_in, d_out)  -  d_in is the SECOND dimension (index 1)

# ❌ WRONG - contracts with W's LAST dimension
VS = torch.einsum('bls,hvs->bhlv', S, W)  # s matches W's dim 2 (last)

# ✅ CORRECT - contracts with W's SECOND dimension
VS = torch.einsum('bls,hsv->bhlv', S, W)  # s matches W's dim 1 (second-to-last)
```

### Verification Pattern

Always verify K.dot equivalence with random data:
```python
import numpy as np
import tensorflow as tf
import tensorflow.keras.backend as K
import torch

S = np.random.randn(2, 5, 128).astype(np.float32)
W = np.random.randn(4, 128, 64).astype(np.float32)

tf_result = K.dot(tf.constant(S), tf.constant(W)).numpy()   # (2, 5, 4, 64)
pt_result = torch.einsum('bls,hsv->blhv', torch.tensor(S), torch.tensor(W)).numpy()

np.testing.assert_allclose(tf_result, pt_result, atol=1e-6)  # must pass
```

### K.permute_dimensions Mapping

After K.dot, TF typically reorders dimensions with `K.permute_dimensions`.
Map the full chain:

```python
# TF: result = K.permute_dimensions(K.dot(S, W), (0, 2, 1, 3))
#     K.dot:    (batch, length, heads, dim)  
#     permute:  (batch, heads, length, dim)
#
# PyTorch equivalent (single einsum):
result = torch.einsum('bls,hsv->bhlv', S, W)  # directly (batch, heads, length, dim)
```

## Step 4: Weight Mapping

### Determine Weight Order

TF pickle/checkpoint weight order may NOT match code definition order.
Always inspect the actual order first:

```python
import pickle
with open('model.pkl', 'rb') as f:
    data = pickle.load(f)
for i, w in enumerate(data['weights']):
    print(f"[{i:3d}] shape={str(w.shape):25s}")
```

Then map each weight to the corresponding PyTorch parameter by shape matching.

### Weight Conversion Checklist

For each weight array:
- [ ] Dense kernel: **transpose** `.T`
- [ ] Dense bias: direct copy
- [ ] Conv1D kernel: **transpose** `np.transpose(w, (2,1,0))`
- [ ] Conv1D bias: direct copy
- [ ] LayerNorm gamma/beta: direct copy
- [ ] Embedding: direct copy (no transpose)
- [ ] Custom attention weights (Wq/Wk/Wv): usually direct copy, but verify shape

## Step 5: Layer-by-Layer Verification

This is the most important step. Never skip it.

### Create Debug Scripts

Create paired debug scripts that print identical statistics at every layer:

```python
# Both GPU (TF) and NPU/CPU (PyTorch) scripts should print:
for layer_name, output in layer_outputs:
    print(f"{layer_name:45s} shape={str(output.shape):25s} "
          f"mean={output.mean():.6f} std={output.std():.6f} "
          f"min={output.min():.6f} max={output.max():.6f}")
```

### Identify Divergence Point

Compare outputs layer by layer. The FIRST layer where mean/std diverge
significantly (>1e-3) reveals the bug location.

Typical pattern:
```
embedding:              GPU mean=0.000829  NPU mean=0.000829  ✅ match
dense-global-input:     GPU mean=-0.005728 NPU mean=-0.005728 ✅ match
global-merge1-norm-b1:  GPU mean=-0.031465 NPU mean=0.017317  ❌ DIVERGED
```
→ Bug is between `dense-global-input` and `global-merge1-norm-block1`.

### Common Divergence Sources (ranked by frequency)

1. **einsum dimension mismatch** (K.dot semantics) - causes total output corruption
2. **LayerNorm epsilon** (1e-3 vs 1e-5) - causes gradual drift amplified through layers
3. **Conv1D weight transpose wrong** - causes garbage output from convolutions
4. **Dense weight not transposed** - causes completely wrong linear projections
5. **Activation variant mismatch** (approximate vs exact GELU) - minor drift

## Step 6: Fine-tuning Verification

When converting fine-tuning code, also verify:

### Hidden Layer Concatenation

If TF code uses `get_model_with_hidden_layers_as_outputs` or similar to
concatenate hidden layers for the fine-tuning head:

1. Check exactly WHICH layers TF collects (filter by name + type)
2. Some layer names in filters may not exist in the model (dead filters)
3. Match the concatenated dimension exactly

### Optimizer Differences

| Property | TF Adam | PyTorch Adam |
|----------|---------|-------------|
| Default epsilon | 1e-7 | 1e-8 |
| Weight decay | Separate `AdamW` | `weight_decay` param |
| LR schedule | Callbacks | `lr_scheduler` |

These cause minor training dynamics differences but should not affect
final model quality significantly.

## Quick Reference: Conversion Cheat Sheet

```python
# Dense
pt_weight = tf_kernel.T
pt_bias = tf_bias

# Conv1D  
pt_weight = np.transpose(tf_kernel, (2, 1, 0))
pt_bias = tf_bias

# LayerNorm
nn.LayerNorm(dim, eps=1e-3)  # MUST set eps to match TF
pt_weight = tf_gamma
pt_bias = tf_beta

# Embedding
pt_weight = tf_embeddings  # no transpose

# K.dot(S[b,l,s], W[h,s,v]) -> einsum('bls,hsv->blhv', S, W)
# K.dot contracts last dim of A with second-to-last dim of B
```

For detailed weight mapping examples and real conversion scripts,
read `references/weight_conversion_example.md`.
