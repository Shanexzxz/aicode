# 常见问题与排查

## 1. `start.sh -d` 提示「端口被占用」

```bash
ss -ltnp | grep ':<PORT> '
```

- 如果是自己之前残留的进程：`pkill -9 -f '<PROC_PATTERN>'`
- 如果是别的项目：换端口（修改 `.env` 中 `PORT=`）

## 2. 启动后 `status` 显示 ✅ 但 `health: HTTP 000`

- 检查 `HEALTH_PATH` 配的路径在服务里是否真的存在（FastAPI 项目常见 `/api/records`、`/health`）
- 看 `server.log` 是否有报错（路由未注册、bind 失败）

## 3. watchdog 把服务反复重启

- 健康路径返回的是 4xx/5xx → 调整 `HEALTH_PATH` 到一个真正稳定的 GET 接口
- 服务启动慢（>10s）→ 增大 `start.sh` 里 `_spawn` 的 ready 等待循环次数；或在 watchdog 里加大初始宽限期

## 4. 想彻底关停，但服务自己又起来了

watchdog 在跑。停止顺序必须是：

```bash
./watchdog.sh stop
./start.sh stop
```

## 5. `setsid: command not found`（极少见，BusyBox/Alpine）

- Alpine：`apk add util-linux`
- BusyBox：用 `nohup ... &` 替代（但效果略差，session 关闭可能导致进程被波及）

## 6. 多次 `restart` 后日志全没了

`start.sh` 滚动日志只保留 `server.log.1..5`。如果你需要更长保留，改 `_spawn` 里的循环上限，或把日志 `mv` 到带日期戳的文件。

## 7. Node 服务改了端口但代码不生效

代码里硬编码了 `const PORT = 3001`。改成：

```js
const PORT = parseInt(process.env.PORT, 10) || 3001;
const HOST = process.env.HOST || '0.0.0.0';
app.listen(PORT, HOST, ...);
```

## 8. CORS 代理不通

如果前端从公网访问，后端代理 fetch 走出去时遇到 IPv6 优先的 DNS 问题，可在启动命令前加 `node --dns-result-order=ipv4first ...`。

## 9. `npm install` 失败、镜像源慢

```bash
npm config set registry https://registry.npmmirror.com
```

或者在 `_ensure_deps` 里临时设置 `--registry=...`。
