# Kubernetes 学习路线（交作业版）

## 1. 最终目标

- 能把应用部署到 K8s
- 能看懂核心资源对象
- 能排查基础部署问题
- 能理解控制器、调度、服务暴露、配置管理
- 能形成平台视角，而不是只会 kubectl 命令

## 2. 学习阶段

- 第 1 阶段：容器与镜像基础
- 第 2 阶段：Pod / Deployment / Service
- 第 3 阶段：Ingress / ConfigMap / Secret / Volume
- 第 4 阶段：发布、扩缩容、可观测性
- 第 5 阶段：平台化理解与实战

## 3. 第 1 阶段作业

- 自己写一个 Dockerfile
- 把一个应用打成镜像
- 本地运行成功

## 4. 第 2 阶段作业

- 写 Deployment
- 写 Service
- 成功访问服务
- 提交 YAML 与说明文档

## 5. 第 3 阶段作业

- 使用 ConfigMap / Secret
- 接入 Volume
- 配一个 Ingress
- 写出资源关系说明

## 6. 第 4 阶段作业

- 给服务加探针
- 做一次滚动发布
- 做一次回滚
- 配 HPA 或至少理解扩缩容机制
- 输出问题排查记录

## 7. 第 5 阶段作业

- 完成一个完整应用部署方案
- 包含 Go / Java 服务任选其一
- 带配置、日志、发布、回滚说明
- 输出架构图与运维说明

## 8. AI 辅助方式

- 让 AI 解释每个 YAML 字段的作用
- 让 AI 帮你检查资源配置错误
- 让 AI 模拟 Pod 起不来时的排障提问
- 让 AI 帮你总结控制器思维

## 9. 推荐资料

- Kubernetes Docs：<https://kubernetes.io/docs/home/>
- Tutorials：<https://kubernetes.io/docs/tutorials/>
- Concepts：<https://kubernetes.io/docs/concepts/>
- Tasks：<https://kubernetes.io/docs/tasks/>
- Helm Docs：<https://helm.sh/docs/>
- OpenTelemetry：<https://opentelemetry.io/docs/>

## 10. 一句话要求

> **K8s 这条线，不是背 YAML，而是学声明式控制、平台治理、部署与运维能力。**
