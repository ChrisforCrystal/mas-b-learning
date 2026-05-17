# AI Infra 学习路线（交作业版）

## 1. 最终目标

- 理解 AI 平台的核心组成
- 能跑起一个模型服务
- 能做一个最小 AI Gateway / RAG / Agent demo
- 能解释延迟、吞吐、成本、稳定性 tradeoff
- 能从平台视角理解 AI 系统，不只是会调 API

## 2. 学习阶段

- 第 1 阶段：AI 应用基本链路
- 第 2 阶段：模型服务与推理部署
- 第 3 阶段：向量数据库与 RAG
- 第 4 阶段：Agent Runtime 与 Tool 治理
- 第 5 阶段：AI Gateway / Eval / 成本治理实战

## 3. 第 1 阶段作业

- 画出 AI 应用基本链路图
- 解释模型、Prompt、Context、Tool、Memory、Eval
- 写一份通俗版讲解

## 4. 第 2 阶段作业

- 跑起一个模型服务 demo
- 可选 vLLM / Ollama / TGI
- 记录启动方式、请求方式、观测到的指标

## 5. 第 3 阶段作业

- 选一个向量库做最小 RAG demo
- 说明 embedding、检索、召回、上下文拼装在干什么
- 输出误召回和优化思路

## 6. 第 4 阶段作业

- 做一个带 tool 调用的 Agent demo
- 解释 Agent Runtime 是什么
- 写一份 tool 治理说明

## 7. 第 5 阶段作业

- 做一个最小 AI Gateway 方案
- 至少考虑：路由、鉴权、限流、日志、fallback
- 输出 Eval 指标、稳定性风险、成本考虑

## 8. AI 辅助方式

- 让 AI 解释模型服务架构
- 让 AI 审查 RAG 链路
- 让 AI 帮你设计 Eval 指标
- 让 AI 模拟用户问题、错误调用、坏样本

## 9. 推荐资料

- vLLM：<https://docs.vllm.ai/>
- TGI：<https://huggingface.co/docs/text-generation-inference/index>
- Ray：<https://docs.ray.io/>
- KServe：<https://kserve.github.io/website/latest/>
- Triton：<https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/>
- Milvus：<https://milvus.io/docs>
- Qdrant：<https://qdrant.tech/documentation/>
- Weaviate：<https://docs.weaviate.io/>
- pgvector：<https://github.com/pgvector/pgvector>
- LangGraph：<https://langchain-ai.github.io/langgraph/>

## 10. 一句话要求

> **AI Infra 这条线，不只是会调用模型，而是理解模型服务、网关、检索、Agent、Eval、成本和治理。**
