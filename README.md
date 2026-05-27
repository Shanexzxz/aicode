# aicode

存放可复用的 AI / CodeBuddy 资产，例如 Skill、Prompt、脚本模板等。

## 目录结构

```
skills/                              CodeBuddy / Claude Code 可加载的技能包
  local-server-deploy/               在本机 Linux 服务器上以统一方式部署项目
    SKILL.md                         技能说明 + 9 步工作流
    assets/                          start.sh / watchdog.sh / .gitignore 模板
    references/                      recipes / 端口登记 / 故障排查
```

## Skills

### `local-server-deploy`

为每个项目生成一套标准的 `start.sh` + `watchdog.sh`：

- 后台启动（`setsid + nohup`，无需 systemd / pm2 / Docker）
- 统一命令：`start / -d / stop / restart / status / logs`
- `server.log` 滚动保留 5 份；端口占用、孤儿进程清理
- `watchdog.sh` 每 20s 健康探测，连续 2 次失败自动重启
- `.env` 可覆盖 `PORT` / `HOST` / `HEALTH_PATH`
- 绑定 `0.0.0.0` 暴露到局域网，loopback 走健康检查

适合 Node 单入口、Python 单入口、纯静态目录三类项目，详见 `skills/local-server-deploy/SKILL.md` 与 `references/recipes.md`。

## 在 CodeBuddy / Claude Code 中使用

将 `skills/local-server-deploy/` 复制（或软链）到本机的 Skills 目录，例如：

```bash
mkdir -p ~/.codebuddy/skills
cp -r skills/local-server-deploy ~/.codebuddy/skills/
# 或者
ln -s "$PWD/skills/local-server-deploy" ~/.codebuddy/skills/local-server-deploy
```

然后在对话中提到 "部署到本服务器"、"加守护进程"、"deploy locally" 等关键词，IDE 会自动加载该 Skill。
