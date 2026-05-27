# 本机端口登记（用于避免冲突）

> 下面表格是**示例数据**（来自首位采用本技能的开发机），克隆到新机器后请清空并按实际情况重新登记。

部署新项目前先 `ss -ltnp | grep -E ':(80|81|3000|3001|8000|8001|8002|8080|8081)\b'` 实时核对，再来这里登记。

| 端口 | 项目 | 路径 | 备注 |
|---|---|---|---|
| 8000 | Daily Digest | `/data/workspace/Daily Digest` | FastAPI |
| 8001 | ai-kanban | `/data/workspace/ai-kanban` | 静态托管（demo/） |
| 3001 | arbitrage | `/data/workspace/arbitrage` | Express + 静态 |
| 8002 | trade-update | `/data/workspace/trade-update` | 静态托管（根目录，trade-update.html） |
| 8080 | open-webui | (容器/系统) | uvicorn `open_webui.main:app` |
| 36000 | sshd | - | 系统 SSH，不要占用 |

## 推荐分配规则

- 新 Node 项目优先：`3002`、`3003`、`3004`...
- 新 Python 项目优先：`8002`、`8003`、`8004`...
- 避免 80/443/3306/5432/6379/27017 等知名端口
- 避免 11434（ollama 本地占用）

> 该文件由部署技能在新项目落地时**追加**一行，不要随意删除历史项。
