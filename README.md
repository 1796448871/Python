# 根目录
一些大学期间的学习记录，包含但不限于——刷题、机器学习、算法、Py基本语法学习

# Agent-SSS
该目录26-9创建
主要是学习Ai、大模型相关知识
环境推荐Github的Codespace非常好用方便，相当于自己一个免费的linux开发机

```做这些学习的时候记得先终端进入这个目录```

## 密钥配置

Agent-SSS/.env

```
# 联网搜索
TAVILY_API_KEY=

# LangSmith产品
LANGSMITH_TRACING=false

# 百炼
DASHSCOPE_API_KEY=

# Mineru文档解析
MINERU_TOKEN=
```



Agent-SSS/deploy/milvus/user.yaml
```
credential:
  dashscope_apikey:
    apikey: 
function:
  rerank:
    model:
      providers:
        ali:
          credential: dashscope_apikey
          # url: https://dashscope.aliyuncs.com/api/v1/services/rerank/text-rerank/text-rerank
  textEmbedding:
    providers:
      dashscope:
        credential: dashscope_apikey
```

配置后参照该项目将相关文件的路径设置到.gitignore中