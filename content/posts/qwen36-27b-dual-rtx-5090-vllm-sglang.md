---
title: "双 RTX 5090 部署 Qwen3.6-27B：vLLM 与 SGLang 对比"
date: 2026-07-26
draft: false
description: "记录使用两张 RTX 5090，通过 vLLM 和 SGLang 在本地部署 Qwen3.6-27B 的完整过程与性能对比。"
summary: "记录双 RTX 5090 部署 Qwen3.6-27B 的环境配置、服务启动、性能测试与问题排查。"
categories:
  - llm-deployment
tags:
  - Qwen3.6
  - RTX 5090
  - vLLM
  - SGLang
  - 本地部署
ShowToc: true
TocOpen: true
layout: reinforcement-learning-book
---

## 背景

本文记录使用两张 RTX 5090，通过 vLLM 和 SGLang 在本地部署 Qwen3.6-27B 模型的过程。

## 使用 vLLM 部署 

### vLLM 环境设置 0.19.0

```sh
export HF_HUB_OFFLINE=1
export OMP_NUM_THREADS=16
export VLLM_SLEEP_WHEN_IDLE=0
export VLLM_ALLOW_LONG_MAX_MODEL_LEN=0
export VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS=1

export NCCL_P2P_DISABLE=1

export CUDA_VISIBLE_DEVICES=1,2
export CUDA_HOME="/usr/local/cuda-13.1"
```

### 启用 MTP 

```sh
vllm serve /data/models/Qwen/Qwen3.6-27B-FP8 \
  --served-model-name qwen3.6-27b \
  --tensor-parallel-size 2 \
  --pipeline-parallel-size 1 \
  --gpu-memory-utilization 0.95 \
  --limit-mm-per-prompt '{"image": 0, "audio":0,"video": 0}' \
  --mm-encoder-attn-backend FLASH_ATTN \
  --speculative-config '{"method":"qwen3_next_mtp","num_speculative_tokens":3}' \
  --attention-backend FLASHINFER \
  --trust-remote-code \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --no-enable-prefix-caching \
  --enable-chunked-prefill \
  --async-scheduling \
  --max-num-seqs 8 \
  --max-num-batched-tokens 4096 \
  --override-generation-config '{"temperature": 0.6, "top_p": 0.95, "top_k": 20, "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty":1.0, "max_tokens":32000}' \
  --default-chat-template-kwargs '{"enable_thinking": false}' \
  --host 0.0.0.0 \
  --port 4010

```

- 关闭多模态 --limit-mm-per-prompt '{"image": 0, "audio":0,"video": 0}'  上下文可以跑满并且还有空余
```sh
(EngineCore pid=1034299) INFO 07-26 17:03:51 [kv_cache_utils.py:1744] GPU KV cache size: 406,323 tokens
(EngineCore pid=1034299) INFO 07-26 17:03:51 [kv_cache_utils.py:1745] Maximum concurrency for 262,144 tokens per request: 1.55x
```
- 加上多模态的支持，默认设置屏蔽 --limit-mm-per-prompt '{"image": 0, "audio":0,"video": 0}' 
```sh
(EngineCore pid=1076001) INFO 07-26 18:09:30 [kv_cache_utils.py:1744] GPU KV cache size: 393,216 tokens
(EngineCore pid=1076001) INFO 07-26 18:09:30 [kv_cache_utils.py:1745] Maximum concurrency for 262,144 tokens per request: 1.50x
```

#### 上下文测试

测试工具： https://gengchaogit.github.io/llm_speedtest/ 

提示词长度 (tokens) | 预填充耗时 (ms) | 预填充速度 (tokens/s) | 输出长度 (tokens) | 输出耗时 (ms) | 输出速度 (tokens/s) 
---|---|---|---|---|---
512 | 97.90 | 5229.83 | 391 | 3532.80 | 110.68 
1024 | 174.20 | 5878.30 | 397 | 3581.80 | 110.84 
2048 | 316.63 | 6468.05 | 403 | 3344.00 | 120.51 
4096 | 616.97 | 6638.84 | 449 | 3830.80 | 117.21 
8192 | 1237.56 | 6619.48 | 313 | 2786.80 | 112.32 
16384 | 2540.28 | 6449.67 | 389 | 3606.60 | 107.86 
32768 | 5381.73 | 6088.75 | 377 | 3421.70 | 110.18
65536 | 11865.74 | 5523.13 | 344 | 3555.50 | 96.75 
131072 | 28522.17 | 4595.44 | 366 | 4772.70 | 76.69 

**总吞吐量性能统计 (1 并发)**

- 总预填充吞吐范围: 4595.44 - 6638.84 tokens/s
- 总输出吞吐范围: 76.69 - 120.51 tokens/s
- 平均总预填充吞吐: 5943.50 tokens/s
- 平均总输出吞吐: 107.00 tokens/s

**百分位统计 (P50/P90/P95)**

- Prefill吞吐: P50: 6088.75 | P90: 6623.35 | P95: 6631.10 tokens/s
- Decode吞吐: P50: 110.68 | P90: 117.87 | P95: 119.19 tokens/s

###  启用 DFlash 


```sh
numactl --cpunodebind=1 --membind=1 \
vllm serve /data/models/Qwen/Qwen3.6-27B-FP8 \
  --served-model-name qwen3.6-27b \
  --tensor-parallel-size 2 \
  --pipeline-parallel-size 1 \
  --gpu-memory-utilization 0.92 \
  --speculative-config '{"method": "dflash", "model": "/data/models/z-lab/Qwen3.6-27B-DFlash", "num_speculative_tokens": 8}' \
  --attention-backend FLASH_ATTN \
  --trust-remote-code \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --no-enable-prefix-caching \
  --enable-chunked-prefill \
  --async-scheduling \
  --max-model-len 135000 \
  --max-num-seqs 8 \
  --max-num-batched-tokens 8192 \
  --override-generation-config '{"temperature": 0.6, "top_p": 0.95, "top_k": 20, "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty":1.0, "max_tokens":32000}' \
  --default-chat-template-kwargs '{"enable_thinking": false}' \
  --host 0.0.0.0 \
  --port 4010

```

- --max-num-batched-tokens 4096 会报错无法启动 

```sh
(EngineCore pid=1262649) INFO 07-26 23:54:03 [kv_cache_utils.py:1744] GPU KV cache size: 184,972 tokens
(EngineCore pid=1262649) INFO 07-26 23:54:03 [kv_cache_utils.py:1745] Maximum concurrency for 135,000 tokens per request: 1.37x
```

#### 上下文测试


提示词长度 (tokens) | 预填充耗时 (ms) | 预填充速度 (tokens/s) | 输出长度 (tokens) | 输出耗时 (ms) | 输出速度 (tokens/s)
---|---|---|---|---|---
512 | 102.00 | 5019.61 | 373 | 3728.80 | 100.03
1024 | 170.30 | 6012.92 | 428 | 4131.10 | 103.60
2048 | 307.57 | 6658.72 | 338 | 3485.90 | 96.96
4096 | 599.07 | 6837.21 | 382 | 4051.50 | 94.29
8192 | 1275.72 | 6421.47 | 505 | 8417.80 | 59.99
16384 | 2554.90 | 6412.78 | 398 | 10622.30 | 37.47
32768 | 5313.03 | 6167.48 | 423 | 18308.40 | 23.10
65536 | 11655.03 | 5622.98 | 367 | 29807.70 | 12.31
131072 | 27661.27 | 4738.47 | 443 | 65173.60 | 6.80

**总吞吐量性能统计 (1 并发)**

- 总预填充吞吐范围: 4738.47 - 6837.21 tokens/s
- 总输出吞吐范围: 6.80 - 103.60 tokens/s
- 平均总预填充吞吐: 5987.96 tokens/s
- 平均总输出吞吐: 59.39 tokens/s

**百分位统计 (P50/P90/P95)**

- Prefill吞吐: P50: 6167.48 | P90: 6694.42 | P95: 6765.81 tokens/s
- Decode吞吐: P50: 59.99 | P90: 100.75 | P95: 102.18 tokens/s


## 使用 SGLang 部署 

### SGLang 环境设置 v0.5.14

```sh
export HF_HUB_OFFLINE=1
export OMP_NUM_THREADS=8
export CUDA_VISIBLE_DEVICES=1,2
export CUDA_HOME="/usr/local/cuda-13.1"

export NCCL_P2P_DISABLE=1

export SGLANG_ENABLE_SPEC_V2=1
export SGLANG_ENABLE_DFLASH_SPEC_V2=1
export SGLANG_ENABLE_OVERLAP_PLAN_STREAM=1
export SGLANG_ALLOW_OVERWRITE_LONGER_CONTEXT_LEN=1
```

### 启用 DFlash 

```sh
numactl --cpunodebind=1 --membind=1 \
sglang serve \
    --model-path /data/models/Qwen/Qwen3___6-27B-FP8 \
    --served-model-name qwen3.6-27b \
    --speculative-algorithm DFLASH \
    --speculative-draft-model-path /data/models/z-lab/Qwen3___6-27B-DFlash \
    --speculative-num-draft-tokens 4 \
    --speculative-num-steps 3 \
    --speculative-eagle-topk 1 \
    --tp-size 2 \
    --disable-custom-all-reduce \
    --max-running-requests 8 \
    --chunked-prefill-size 2048 \
    --language-only \
    --allow-auto-truncate \
    --kv-cache-dtype bf16 \
    --reasoning-parser qwen3 \
    --tool-call-parser qwen3_coder \
    --trust-remote-code \
    --max-total-tokens 250000 \
    --mem-fraction-static 0.9 \
    --host 0.0.0.0 \
    --port 4010
```

#### 上下文测试

提示词长度 (tokens) | 预填充耗时 (ms) | 预填充速度 (tokens/s) | 输出长度 (tokens) | 输出耗时 (ms) | 输出速度 (tokens/s)
---|---|---|---|---|---
512 | 117.50 | 4357.45 | 1024 | 8818.60 | 116.12
1024 | 230.45 | 4443.48 | 1024 | 8976.00 | 114.08
2048 | 341.90 | 5990.06 | 1024 | 6562.40 | 156.04
4096 | 674.28 | 6074.67 | 1024 | 9100.10 | 112.53
8192 | 1374.76 | 5958.86 | 1024 | 8915.70 | 114.85
16384 | 2799.52 | 5852.44 | 1024 | 8703.00 | 117.66
32768 | 5896.21 | 5557.46 | 1024 | 8490.30 | 120.61
65536 | 13082.90 | 5009.29 | 1024 | 8113.60 | 126.21
131072 | 32932.88 | 3979.97 | 1024 | 9736.70 | 105.17

**总吞吐量性能统计 (1 并发)**

- 总预填充吞吐范围: 3979.97 - 6074.67 tokens/s
- 总输出吞吐范围: 105.17 - 156.04 tokens/s
- 平均总预填充吞吐: 5247.08 tokens/s
- 平均总输出吞吐: 120.36 tokens/s

**百分位统计 (P50/P90/P95)**

- Prefill吞吐: P50: 5557.46 | P90: 6006.98 | P95: 6040.83 tokens/s
- Decode吞吐: P50: 116.12 | P90: 132.17 | P95: 144.11 tokens/s


## 总结

- SGLang DFlash 表现最佳，长上下文下解码不受影响。

> **测试环境备注**：以上所有测试均使用原版驱动 Driver Version: 595.45.04，未启用 P2P（`NCCL_P2P_DISABLE=1`）。
