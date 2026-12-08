# PACE

> Polarisbyte Advanced Chat Engine

一个主要面向 DeepSeek API 的独立聊天客户端。 
可接入其他模型 API

- 用户自行填写 API Key
- Key 只保存在本地
- 不做中转、不共享额度、不套壳抓取
- 界面与品牌完全属于 Polarisbyte

## 核心资产
### DRAG_v1

> 深度增强检索生成（Deep RAG)

面向长对话的档案与回忆架构：

```text
超出上下文机制: 丢弃最早的几轮

→ 分支判断细节信息是否缺失
→ 返回关键词
→ 关键词匹配原对话还原原始消息
→ 模型重载当轮聊天内容，完成生成
```
### DARIA (原DRAG_v2)

> 深度档案与信息回忆智能体（Deep Archive and Recall Information Agent)

面向长对话的档案与回忆架构：

```text
超出上下文机制: 压缩最早的几轮成摘要，包含原对话索引

→ 分支判断细节信息是否缺失（摘要内信息优先触发）
→ 返回摘要索引
→ 摘要索引匹配原对话还原原始消息
→ 模型重载当轮聊天内容，完成生成
```
