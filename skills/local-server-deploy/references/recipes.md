# Recipes — `_run_cmd` 与 `_ensure_deps` 填充范式

`start.sh.tpl` 里有两个占位函数体：`{{RUN_CMD_BODY}}` 和 `{{ENSURE_DEPS_BODY}}`。
渲染时根据项目类型选择对应 recipe 替换进去。`_run_cmd` 输出一个**字符串命令**（会被 `bash -c` 执行），命令必须**前台运行**且尊重 `$PORT` / `$HOST` 环境变量。

## Recipe A: Node.js 单入口（如 Express、Fastify、Koa）

适用：`server/proxy.js`、`app.js` 一类的 Node 服务，端口由代码读 `process.env.PORT`。

```bash
# {{RUN_CMD_BODY}}
echo "node $SCRIPT_DIR/server/proxy.js"
```

```bash
# {{ENSURE_DEPS_BODY}}
if [[ ! -d "$SCRIPT_DIR/server/node_modules" ]]; then
  echo ">>> 首次运行，安装 server/node_modules ..."
  (cd "$SCRIPT_DIR/server" && npm install --no-audit --no-fund) || { echo "❌ npm install 失败"; exit 1; }
fi
```

`PROC_PATTERN` 建议：`node .*server/proxy.js`

> ⚠️ 必须确保 Node 代码用 `process.env.PORT` 而不是硬编码端口，否则 `.env` / 环境变量改端口无效。

## Recipe B: Python 单入口（如 FastAPI/uvicorn、Flask）

适用：`python3 server.py` 这类自带 `if __name__ == "__main__"` 启动逻辑的脚本。

```bash
# {{RUN_CMD_BODY}}
echo "python3 -u $SCRIPT_DIR/server.py"
```

```bash
# {{ENSURE_DEPS_BODY}}
if [[ -f "$SCRIPT_DIR/requirements.txt" ]]; then
  python3 -c "import sys; sys.exit(0)" 2>/dev/null
  # pip 安装比较重，仅在显式标记时执行；常见做法是约定首次部署手动 pip install
  :
fi
```

`PROC_PATTERN` 建议：`python3 .*server\.py`

## Recipe C: 纯静态目录（无后端，仅托管 HTML/CSS/JS）

适用：`demo/` 之类只放静态文件的目录，用 Python 内置 `ThreadingHTTPServer` 托管，无需任何依赖。

```bash
# {{RUN_CMD_BODY}}
SERVE_DIR="${SERVE_DIR:-$SCRIPT_DIR/demo}"
cat <<INNER
python3 -u -c "
import sys
from functools import partial
from http.server import ThreadingHTTPServer, SimpleHTTPRequestHandler
handler = partial(SimpleHTTPRequestHandler, directory='$SERVE_DIR')
srv = ThreadingHTTPServer(('$HOST', $PORT), handler)
print(f'Serving $SERVE_DIR on http://$HOST:$PORT', flush=True)
srv.serve_forever()
"
INNER
```

```bash
# {{ENSURE_DEPS_BODY}}
:  # 无依赖
```

`PROC_PATTERN` 建议：`directory='\$SERVE_DIR'`（可以匹配到具体目录，避免误杀其他 http.server）

> 注意：在 Bash heredoc 里，单引号包裹的字符串能避免变量被过早展开。具体渲染时要小心转义，参见 ai-kanban 的 `start.sh` 的 `_serve_cmd()` 函数。

## Recipe D: 通用兜底（任意命令）

适用：上面三种都不匹配时，让用户/AI 自己提供启动命令。

```bash
# {{RUN_CMD_BODY}}
# 由 START_CMD 环境变量提供完整命令
echo "${START_CMD:?请在 .env 中设置 START_CMD}"
```

## 健康检查路径选择

| 服务类型 | 推荐 `HEALTH_PATH` |
|---|---|
| Express / 静态站 | `/`（200 即可） |
| FastAPI/REST 服务 | `/health` 或某个轻量 GET 接口（如 `/api/records`） |
| 仅 WebSocket | 自行新增一个 `/health` GET 接口 |

> 健康检查 URL 在 watchdog 里使用：连续 2 次非 2xx/3xx 就触发 `start.sh restart`。
