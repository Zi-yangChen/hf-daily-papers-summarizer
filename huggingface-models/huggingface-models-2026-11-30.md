# Hugging Face 热门模型技术解析与趋势报告

---

### 一、 今日开源模型设计方向总览

1. **架构创新与端侧演进**：以 **MoE（混合专家架构）** 与 **Looped Transformer（循环 Transformer）** 为代表的高效架构设计正快速普及，极大地提升了小参数量模型在复杂跨模态推理任务中的单位表达效率。
2. **极致量化与部署极致化**：从 **2-bit 三值量化（Ternary）**、**FP8 原生格式** 到 **GSQ/RCO 残差补偿优化**，端侧量化方案已不仅仅停留在传统的 4-bit 阶段，而是向着更低比特、针对特定算子（如代码 Agent、MoE 路由）的结构化保护方向演进。
3. **全模态生成与沉浸式理解**：生成式 AI 正加速迈入“音视频一体化”时代（如文本/图像同步生成带音效视频），同时在超分辨率、高精文字渲染及绝对度量深度估计（Metric Depth）等专业视觉任务上展现出极高的垂直化精度。

---

### 二、 重点热门模型深度分析

#### 1. [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
* **作者与提供者**：Thinking Machines
* **标签与任务类型**：Image-Text-to-Text (多模态理解), MoE (混合专家架构), Looped Transformer (`inkling2_loop`), Conversational, Apache-2.0
* **核心功能与技术特点分析**：
  该模型采用了突破性的 **Looped Transformer（循环 Transformer）** 机制与稀疏混合专家（MoE）的融合架构。在微小参数量下，它通过在推理阶段动态增加层循环迭代步数，实现了计算深度与表征能力的弹性扩展。模型支持图像与文本双模态输入，在保持极低常驻显存开销的同时，具备优秀的多轮图文对话与逻辑推理能力。MoE 路由机制保障了不同领域专家在多任务条件下的精确激活，有效收敛了小模型的容量瓶颈。官方提供了标准的 SafeTensors 格式与完备的评估基准，为端侧小微型多模态大模型的开发树立了新标杆。
* **潜在应用前景与影响力**：
  为移动终端、物联网设备及边缘计算节点提供了超轻量级视觉-语言交互解决方案，同时对学术界研究循环架构与 MoE 的深度结合具有极高的参考价值。

---

#### 2. [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)
* **作者与提供者**：Prism ML
* **标签与任务类型**：Ternary (三值量化), 2-bit (超低位比特), llama.cpp / GGUF, CUDA / Metal, On-device (端侧推理)
* **核心功能与技术特点分析**：
  该模型是针对 Bonsai-2.5-27B 实施极致 **三值（Ternary / 2-bit）量化** 的代表性成果。通过将权重矩阵投影至 $\{-1, 0, 1\}$ 三值集合，大幅降低了推理过程中的显存带宽依赖，并将大量浮点乘法转化为简单的位移与加减法运算。模型原生导出为 GGUF 格式，全面适配 `llama.cpp` 生态，支持 CUDA 与 Apple Metal 硬件级加速。即便压缩至近乎极限的 2-bit 级别，得益于先进的量化噪声补偿算法，它依然保留了 27B 基础模型的大部分逻辑理解能力。这种极端的压缩技术使得 27B 级别的中大型语言模型在普通消费级显卡甚至高配移动终端上的本地离线运行成为可能。
* **潜在应用前景与影响力**：
  打破了 20B+ 参数规模模型部署在消费级硬件上的内存墙限制，为私人离线 AI 助手、低成本边缘计算节点以及高并发私有化服务提供了突破性解法。

---

#### 3. [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)
* **作者与提供者**：Unsloth
* **标签与任务类型**：GGUF 量化, MoE, Image-Text-to-Text, Unsloth 优化, Apache-2.0
* **核心功能与技术特点分析**：
  由 Unsloth 团队使用其高效的量化与微调优化框架对 `thinkingmachines/Inkling-2-Mini` 进行二次量化转换。针对 Inkling 2 特有的循环架构与 MoE 路由结构，Unsloth 进行了专门的 GGUF 算子适配与权重对齐。其独特的量化算法能够在最大化挤压显存占用的同时，显著低于传统量化方案的困惑度（Perplexity）损失。模型全面兼容 `llama.cpp`，支持 CPU/GPU 混合分层推理。凭借超过 **390 万次** 的惊人下载量，它已被开源社区广泛验证。Apache-2.0 协议更确保了其在商业落地中的合规性与易用性。
* **潜在应用前景与影响力**：
  极大地加速了轻量级多模态 MoE 模型在开源开发者群体的普及，是构建轻量级端侧视觉 Agent 的开箱即用首选方案。

---

#### 4. [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3)
* **作者与提供者**：SulphurAI
* **标签与任务类型**：MiniMax-H3 衍生微调 (base_model:MiniMaxAI/MiniMax-H3), 文本生成, 深度对齐
* **核心功能与技术特点分析**：
  该模型基于国产前沿架构 MiniMax-H3 进行深度指令微调与领域知识强化。它完整继承了 MiniMax-H3 架构在长文本上下文理解与复杂逻辑链推导上的固有优势。SulphurAI 团队对其进行了针对性的对齐训练（Alignment），显著优化了提示词响应质量与长程对话的上下文连贯性。模型在保持原架构高吞吐效率的同时，大幅收敛了特定场景下的输出幻觉问题。底层架构融合了高效的线性与混合注意力机制，使得处理大规模上下文时的算力开销得以优化。在开源社区中表现出优异的语气自然度与指令遵循精度。
* **潜在应用前景与影响力**：
  为基于新型前沿架构大模型的二次微调与私有化落地提供了优秀范例，适用于长文档总结、复杂业务工作流自动化及专业对话系统。

---

#### 5. [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)
* **作者与提供者**：Lightricks
* **标签与任务类型**：Diffusion-single-file, 多模态生成 (Text-to-Video, Image-to-Video, Video-to-Video, Audio-to-Video, Audio-Video 双向生成)
* **核心功能与技术特点分析**：
  LTX-2.5 是 Lightricks 推出的全模态音视频生成与转换扩散模型。它打破了传统单模态生成的界限，在统一的隐空间（Latent Space）内实现了文本、图像、视频以及音频的任意跨模态转换与同步生成。内置先进的时序扩散架构，能够精准捕捉物理世界运动规律并输出视听对齐的高保真视频。模型采用单文件（single-file）结构打包，大幅简化了复杂扩散流水线的部署门槛。无论是文字驱动视频生成，还是根据视频自动配音/根据音频生成视频，该模型均表现出极强的控制力与时序一致性。
* **潜在应用前景与影响力**：
  标志着开源多模态扩散生成进入视听一体化阶段，将深度赋能影视后期特效制作、游戏资产生成、短视频自动化创作及虚拟人互动。

---

#### 6. [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF)
* **作者与提供者**：ISTA-DASLab (学术机构)
* **标签与任务类型**：GSQ (分组度量量化), RCO (残差补偿优化), 混合精度量化, GGUF, MoE
* **核心功能与技术特点分析**：
  由知名学术机构 ISTA-DASLab 推出，聚焦于利用前沿量化技术对 `Inkling-2-Mini` 进行深度剪枝与压缩。模型引入了 **GSQ (Group Quantization)** 与 **RCO (Residual Compensation Optimization)** 联合量化框架。通过分析 MoE 专家路由与循环 Transformer 激活值的敏感度，对模型不同层实施非对称的混合精度分配。RCO 技术则在量化后引入微小残差补偿，有效纠正了低比特量化导致的激活值偏置漂移。导出的 GGUF 模型在保持极高压缩比的同时，最大限度保留了视觉-语言理解的精度，展示了学术界最新的量化工程成果。
* **潜在应用前景与影响力**：
  为复杂 MoE 架构与循环 Transformer 的低比特量化提供了极具价值的理论与工程示范，推动学术量化成果向工业级端侧部署的快速转化。

---

#### 7. [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)
* **作者与提供者**：Kandinsky Lab
* **标签与任务类型**：Image Super-Resolution (图像超分辨率), Image-to-Image, Diffusers 管道, MIT 协议
* **核心功能与技术特点分析**：
  Kandinsky-ImageSR-2.0 是 Kandinsky 团队基于扩散先验打造的高精度图像超分辨率重建模型。模型原生适配 `diffusers` 库中的 `KandinskyImageSRPipeline` 管道，调用极为便捷。与传统基于 GAN 的超分方案不同，该模型利用强大的生成式扩散先验，在放大低分辨率图像的同时，能够智能补全逼真的高频纹理细节与光影层次。它能有效消除图像压缩伪影、模糊和噪点，在保持原始语义结构高度一致的前提下大幅提升画质。MIT 许可协议赋予了开发者极高的商业自由度。
* **潜在应用前景与影响力**：
  在老旧影像修复、电商高精切图、游戏纹理增强及大屏显示渲染等业务场景中具备直接落地价值，显著提升了图像超分任务的自动化与逼真度。

---

#### 8. [llamaindex/OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1)
* **作者与提供者**：LlamaIndex
* **标签与任务类型**：ONNX 引擎, LiteParse, OCR (光学字符识别), Document Parsing (文档解析), Markdown/Table/Layout
* **核心功能与技术特点分析**：
  OCRia-nano-1 是由 LlamaIndex 推出的超轻量级端侧文档解析与 OCR 专用模型。模型基于 ONNX 运行时导出，具备跨平台的极致推理速度与低显存/内存占用。核心聚焦于复杂文档版面分析（Layout Analysis）、表格结构高精度提取以及非结构化 PDF 向标准 Markdown 的转换。作为 LiteParse 解析引擎的核心组件，它无需庞大的端到端视觉大模型显存，在 CPU 级硬件上即可实现毫秒级响应。专门针对多列排版、嵌入图表和排版元素进行了深度优化，充分满足了企业级 RAG 系统的数据预处理需求。
* **潜在应用前景与影响力**：
  是 RAG（检索增强生成）数据 ETL 流水线中的关键利器，大幅降低了企业处理海量文档与扫描件的算力成本，推动知识库构建的全面轻量化。

---

#### 9. [AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF)
* **作者与提供者**：AtomicChat
* **标签与任务类型**：Uncensored (解锁对齐限制), LoRA 微调, GGUF / llama.cpp, Image-Text-to-Text
* **核心功能与技术特点分析**：
  该模型是对 `Inkling-2-Mini` 进行去安全对齐（Uncensored/Unfiltered）微调后的 GGUF 版本。通过 LoRA 技术在特定数据集上重新训练，移除了原模型中过度敏感的安全拒绝机制。模型完整保留了 Inkling 2 的多模态视觉理解能力与循环 MoE 架构的高效性能。借助 GGUF 格式，它可以极其便捷地部署于个人 PC 或本地离线沙盒环境中。去除了安全护栏后，模型能够更加直接、无偏差地遵循用户给出的复杂或特殊领域指令，输出符合原语意逻辑的应答。
* **潜在应用前景与影响力**：
  非常适合学术界进行大模型安全边界研究、红队测试（Red Teaming）、安全渗透评估以及特定本地自由创作场景。

---

#### 10. [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)
* **作者与提供者**：NVIDIA (英伟达)
* **标签与任务类型**：Nemotron 架构 (Nemotron-H), Image Generation (图像生成), 30B 级巨量参数, Safetensors
* **核心功能与技术特点分析**：
  这是英伟达实验室推出的 300 亿参数级别的旗舰级图像生成大模型。模型采用了英伟达自研的 Nemotron-H 混合架构（A3B 策略），在巨量参数规模下实现了优异的并行计算效率。模型旨在突破现有扩散模型在复杂文本提示词深度理解、空间构图排布以及高精细节渲染上的性能瓶颈。30B 的参数量赋予了它极强的世界知识表征能力与艺术风格迁移灵活性。模型针对 Hopper 及新一代 GPU 架构进行了深度的 TensorRT 与 FlashAttention 算子优化，代表了工业级图像生成的顶尖技术实力。
* **潜在应用前景与影响力**：
  重新定义了高精图像生成的技术上限，为影视工业级渲染、AIGC 顶尖设计及下一代视觉大模型底座的研究提供了强悍的基础设施支持。

---

#### 11. [inworld/voice-isolator](https://huggingface.co/inworld/voice-isolator)
* **作者与提供者**：Inworld AI
* **标签与任务类型**：Speech Enhancement (语音增强), Noise Suppression (噪声抑制), Voice Isolation, 48kHz 高采样率
* **核心功能与技术特点分析**：
  Voice-isolator 是 Inworld AI 为高逼真 NPC 交互与实时语音通信打造的高保真语音隔离与降噪模型。模型原生支持 **48kHz 专业级采样率**，能够精细保留人声的频响细节与音色质感。算法能够自动从极度嘈杂的环境背景音（如风噪、机械声、混响或多人杂音）中精准提取并分离目标主讲人声。计算流程具备超低时延的推断特性，适合集成于实时音视频流媒体传输管道中。不同于传统统计降噪算法，它利用神经网络先验极大地收敛了降噪过程中的相位失真与机械电音感。
* **潜在应用前景与影响力**：
  可广泛应用于游戏实时语音聊天、播客与影视音频后期清理、智能座舱语音交互及远程会议系统的音频降噪升级。

---

#### 12. [apple/DepthPro2](https://huggingface.co/apple/DepthPro2)
* **作者与提供者**：Apple (苹果公司)
* **标签与任务类型**：Metric Depth (绝对度量深度估计), Monocular Depth (单目深度), Video Depth, ArXiv:2611.26603
* **核心功能与技术特点分析**：
  DepthPro2 是苹果公司发布的最新一代单目与视频绝对度量深度估计模型。该模型可以在无需相机内参（Intrinsics）的前提下，从单张静态图像或连续视频流中预测出具备真实物理单位（米）的绝对深度图。模型具备极高的高频边缘锐度与亚像素级的空间结构识别能力。针对视频序列，DepthPro2 引入了时序一致性约束，显著消除了逐帧预测中的深度漂移与闪烁现象。推理管道经过极致精简，极其适配移动端与边缘计算芯片（如 Apple Neural Engine）的高效推断。
* **潜在应用前景与影响力**：
  是苹果 Vision Pro 物理世界建模、自动驾驶机器人视觉导航、三维场景重建及 AR 效果叠加的底层关键技术，对计算摄影与空间计算领域具有重大推动作用。

---

#### 13. [baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview)
* **作者与提供者**：百度 (Baidu)
* **标签与任务类型**：ERNIE 5.5 架构, MoE (混合专家架构), Agent 智能体支持, 极速文本生成, Safetensors
* **核心功能与技术特点分析**：
  ERNIE-5.5-Flash-Preview 是百度推出的新一代轻量极速版文心大模型预发布版本。模型采用了先进的 ERNIE 5.5 MoE 架构，通过细粒度专家路由切分，极大地降低了单次推理的激活参数量与首 token 延迟（TTFT）。专门针对 AI Agent（智能体）复杂任务编排、Function Calling（函数调用）及长链路逻辑推理进行了深度微调。中英文双语能力强劲，在知识问答、代码生成与指令遵循上保持高水准。Flash 版本的推出主打高吞吐与低成本，适配高并发商业化服务环境。
* **潜在应用前景与影响力**：
  将大幅降低企业级 AI Agent 与高并发大模型应用的部署与 API 调用成本，巩固了百度在国产大模型生态与端到端 Agent 商业落地中的领先地位。

---

#### 14. [orcarouter/Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF)
* **作者与提供者**：OrcaRouter
* **标签与任务类型**：Abliterated (拒绝向量擦除), GGUF / llama.cpp, Local AI, MoE, Inkling-2-Mini
* **核心功能与技术特点分析**：
  该模型基于 `Inkling-2-Mini`，采用了前沿的 **Abliteration（拒绝向量擦除）** 技术进行后处理。与常规重新微调不同，Abliteration 通过正交化干预模型内部激活层中的“安全拒绝方向”，从而在不改变基础模型知识分布与推理能力的情况下精准剥离拒绝机制。这使得该 GGUF 模型在保持原先多模态与循环 MoE 高效表现的同时，对各类边缘提示词展现出极高的服从度。适配 `llama.cpp` 生态，支持完全本地离线运行。该技术代表了开源社区在模型可控干预与向量层面对齐方向的最新探索。
* **潜在应用前景与影响力**：
  为大模型可解释性研究（如向量对齐机制与拒绝激活层分析）提供了理想的实验对象，同时也满足了本地私有化部署中对绝对指令服从的要求。

---

#### 15. [inclusionAI/Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air)
* **作者与提供者**：Inclusion AI (包含人工智能)
* **标签与任务类型**：FP8 原生量化, MoE VL (混合专家多模态视觉语言), bailing_moe_v3_vl, Safetensors, MIT 许可
* **核心功能与技术特点分析**：
  Ling-3.2-air 是 Inclusion AI 推出的轻量高效多模态视觉语言大模型。底座基于 `bailing_moe_v3_vl` 架构，融合了自研的动态混合专家路由机制。模型原生采用低精度 **FP8 数据格式** 发布，在大幅减少显存占用的同时保留了媲美 FP16 的高精度表征能力。能够高效处理复杂的图像-文本跨模态理解、文档 OCR 分析以及多轮视觉对话任务。MIT 协议赋予了其极高的开源合规自由度。架构在计算密集型层与访存密集型层进行了针对性优化，极大地提升了 Hopper 及现代 GPU 上的推理吞吐量。
* **潜在应用前景与影响力**：
  为高效部署云端及边缘端多模态视觉 Agent 提供了强力的基础模型支撑，推动了原生 FP8 大模型在工业界落地中的实际应用。

---

#### 16. [strata-engine/Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata)
* **作者与提供者**：Strata Engine / DSpark
* **标签与任务类型**：Looped Transformer (循环 Transformer), Inkling2_loop, MoE, 弹性计算, Image-Text-to-Text
* **核心功能与技术特点分析**：
  Strata Engine 团队针对 `Inkling-2-Mini` 推出的专用推理引擎优化变体。核心亮点在于深化了对 Looped Transformer 权重的利用与分层（Strata）量化裁剪。通过在推理阶段动态调整循环步数（Loop Count），实现了计算延迟与输出准确率之间的 **弹性平衡（Elastic Compute）**。结合 Strata Engine 自研的离散并行与专家路由调度（dspark），有效降低了循环结构造成的流水线停顿。在图像与文本的多模态处理中，模型能够根据输入复杂程度自动选择最佳推理深度。
* **潜在应用前景与影响力**：
  探索了弹性计算大模型的工程落地范式，为动态算力调度、低功耗边缘端多模态推理场景提供了创新思路。

---

#### 17. [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)
* **作者与提供者**：Qwen Team (通义千问 / 阿里云)
* **标签与任务类型**：Image-Text-to-Text (全模态理解), Conversational, Qwen3.5 衍生架构, Apache-2.0 协议
* **核心功能与技术特点分析**：
  拥有 **2.2 万+ Likes** 及 **550 万+ 下载量** 的全网现象级大模型，是通义千问开源家族的重磅迭代成果。采用 27B 中等黄金参数量设计，兼顾了顶级大模型的能力涌现与单卡可部署的工程实用性。底层架构（`qwen3_5` 演进版）对注意力机制、跨模态融合模块（Vision Tower）进行了深度升级，支持超长上下文窗口与极致逼真的图文协同理解。在复杂数学推理、多语言编程、多轮对话与视觉文档解析等各项权威 Benchmark 上刷新了同量级 SOTA 纪录。模型完全遵循 Apache-2.0 开源协议，且具备完备的开源生态兼容性（vLLM, Ollama, TensorRT-LLM）。
* **潜在应用前景与影响力**：
  已成为全球开发者构建下一代多模态 Agent、企业私有化大模型底座及端云协同系统的绝对首选模型之一，极大推进了通用人工智能（AGI）的开源生态繁荣。

---

#### 18. [sand-ai/MAGI-2-preview](https://huggingface.co/sand-ai/MAGI-2-preview)
* **作者与 temporary 提供者**：Sand AI
* **标签与任务类型**：Audio-Video Generation (音视频协同生成), Text/Image-to-Audio-Video, Safetensors
* **核心功能与技术特点分析**：
  MAGI-2-preview 是 Sand AI 开发的前沿音视频一体化生成模型 Preview 版本。该模型突破了传统“先生成视频后配音”的串行工作流，实现了文本/图像输入下音频与视频轨道的端到端协同联合生成。模型内置对声音波形与视频帧率的对齐注意力网络（Cross-Modal Audio-Visual Alignment），能够精准产生符合画面物理碰撞、角色口型与环境氛围的逼真音效。隐空间扩散机制保证了生成的视频画面平滑与音频高保真度。这一技术的出现大幅收敛了音视频跨模态生成中的时序错位问题。
* **潜在应用前景与影响力**：
  为下一代沉浸式多媒体生成工具提供了核心算法支撑，在短视频自动化生成、虚拟人实时演播及影视特效预览方面展现出巨大的应用潜力。

---

#### 19. [inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)
* **作者与提供者**：Inclusion AI (包含人工智能)
* **标签与任务类型**：Graphic Design (平面设计与排版), Text-Rendering (高精文字渲染), Text-to-Image, bailingmm_moe_v2_lite, Diffusers
* **核心功能与技术特点分析**：
  Ming-Image-0.2-Design 是针对商业平面设计与精准文字渲染场景打造的差异化图像生成模型。基于 `bailingmm_moe_v2_lite` 架构，结合 Diffusers 框架进行了定制开发。模型重点攻克了传统扩散模型在图像中生成中英文文本时经常出现的错字、乱码与字体畸变难题。内置了平面设计美学先验，能够自动理解海报、Logo、宣传单页的空间排版规则与色彩搭配。通过 MoE 专家切分，将文本渲染与视觉风格生成解耦给不同专家模块处理，从而输出媲美专业设计师调优的视觉作品。
* **潜在应用前景与影响力**：
  直接赋能电商海报自动化生成、品牌 Logo 设计、广告营销素材批量生产等商业设计领域，大幅提升平面设计的自动化生产力。

---

#### 20. [nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF)
* **作者与提供者**：Nari Labs
* **标签与任务类型**：Coding-Agent (代码智能体), NariQ 算法量化, GGUF / llama.cpp, Qwen3.8-27B 衍生, ArXiv:2611.26157
* **核心功能与技术特点分析**：
  该模型是 Nari Labs 针对代码生成与 Agent 自动化场景，对 `Qwen3.8-27B` 实施 NariQ 高精量化算法后的 GGUF 版本。引用了最新论文（ArXiv:2611.26157）中提出的结构化权重保护技术，专门对代码语法树解析与长上下文注意力权重进行了量化倾斜保护。在通过 GGUF 格式大幅挤压显存占用的同时，确保了模型在写代码、Debug 以及自我纠错等复杂 Code Agent 任务上的无损性能表现。模型完全兼容 `llama.cpp`，可以在消费级显卡或高配 Mac 上极速运行。
* **潜在应用前景与影响力**：
  为本地化 Code Copilot、自主软件工程 Agent 的低成本部署提供了极具竞争力的选择，显著加速了代码大模型的终端落地。