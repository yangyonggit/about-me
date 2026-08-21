# Hi, 我是 Yang Yong 👋

专注 LLM 推理 / infra 方向，重点研究 vLLM 和 SGLang 的实现，向社区做开源共享，主要是 vLLM-Omni 和 LMCache。此前有游戏开发经验，C++ 背景，熟悉图形学。

喜欢拆解硬核技术：写过技术文章 [《Understanding SGLang's Radix Cache, the LeetCode Way》](https://gist.github.com/yangyonggit/1550b7c80f451f721ca1e56ae87e83e9)，从 LeetCode 经典题出发一步步讲清 SGLang Radix Cache 的实现。  
也翻译过 [*Ray Tracing in One Weekend*](https://github.com/yangyonggit/RayTracingInOneWeekend_CSharp)（C# 实现）。

---

## 🔥 开源贡献

**[vLLM-Omni](https://github.com/vllm-project/vllm-omni)** 开源项目，主要负责 MOSS-TTS 推理管线的正确性与性能优化。

| PR / RFC | 内容 | 效果 |
|---|---|---|
| [#4157](https://github.com/vllm-project/vllm-omni/pull/4157) | 为 MOSS-TTS codec decoder 引入 CUDA Graph capture/replay，消除 Python 调度开销 | 端到端平均延迟 **-7.6%** |
| [#4230](https://github.com/vllm-project/vllm-omni/pull/4230) | 将 MOSS-TTS talker 中的 `2*n_vq` 次串行 kernel launch 合并为 2 次 batched matmul/embedding gather | A6000 上延迟 **-39%**；经外部在 H20 上独立验证：延迟 **-42%**，吞吐量 **2.6x**（并发数 8） |
| [#4415](https://github.com/vllm-project/vllm-omni/pull/4415) | 修复批处理下的跨请求音频串扰 bug —— 改为按请求分列传输，并修正 prefill+decode 混合场景下的 token-span 行映射 | 正确性修复 |
| [RFC #4316](https://github.com/vllm-project/vllm-omni/issues/4316) | 定位上述批处理 bug 的根因并设计修复方案，同时提出涵盖四个 PR 的 batched-decode dispatch 与 CUDA Graph bucketing 方案 | 设计文档 |
| [#4220](https://github.com/vllm-project/vllm-omni/pull/4220)、[#4264](https://github.com/vllm-project/vllm-omni/pull/4264) | 修复失效的 MOSS-TTS 端到端测试，补充延迟/吞吐 benchmark 覆盖 | 测试与 benchmark 基础设施 |

以上均已合并到主干。我的方法很简单：读源码、用 Nsight 做 profiling，顺着代码一路查到数字真正变化为止。

---

**[LMCache](https://github.com/LMCache/LMCache)** 贡献过文档：[#3432](https://github.com/LMCache/LMCache/pull/3432) 新增了 `examples/README.md`，为项目下 25 个示例目录建立索引，按「单机基础 → 多实例共享 → 生产运维 → 进阶/生态」四个层次组织，方便新用户找到入口。

---

## 背景

在转向 LLM 推理之前，我做了游戏开发，先后在完美世界、iQIYI 等公司做 C++ 客户端和引擎开发。

