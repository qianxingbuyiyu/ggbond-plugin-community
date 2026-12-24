# GGBond 插件社区仓库

GGBond Launcher（Android）的社区插件目录。任何人都可以通过 Pull Request 投稿自己的 DEX 插件。

- 启动器内「插件市场」→「仓库」→「社区仓库」即可切换到本仓库。
- 目录入口：仓库根目录 `index.json`（schema 版本 1）。
- 官方插件仓库（官方插件不放在本仓库）：`qianxingbuyiyu/ggbond-plugin-market`
- 碰撞/字段/镜像/下载校验规范见官方仓库的 `docs/MARKET_API.md`。

## 投稿方式

1. Fork 本仓库。
2. 把插件 JAR 放到 `plugins/<id>/<id>-<version>.jar`（必须是 Android DEX JAR，包含
   `classes.dex` 与 `META-INF/services/com.ggbond.launcher.LauncherPlugin`）。
3. 在 `index.json` 的 `plugins` 数组里增加一条记录，`id` 不得与已有条目重复。
4. 用本机 Python 计算大小与 SHA-256：

```bash
python3 - <<'PY'
import hashlib, os
p = 'plugins/<id>/<id>-<version>.jar'
raw = open(p, 'rb').read()
print('size:', len(raw))
print('sha256:', hashlib.sha256(raw).hexdigest())
PY
```

5. 提交 Pull Request，说明插件名称、功能、是否需要游戏内命令权限。

## 目录字段

```json
{
  "id": "example.plugin",
  "name": "插件显示名",
  "version": "1.0.0",
  "summary": "一句话简介",
  "description": "较长说明",
  "author": "作者",
  "tags": ["标签"],
  "jar": "plugins/example.plugin/example.plugin-1.0.0.jar",
  "sha256": "64位小写sha256",
  "size": 12345,
  "api_version": 1,
  "min_app_version": "",
  "updated_at": "2026-01-01T00:00:00+08:00"
}
```

投稿前请先在自己的手机上通过插件市场安装并验证插件可正常加载。

## 注意

- 只接受 Android 外部插件（DEX JAR），不接受 APK 或仅 JVM 的 `.class` JAR。
- 插件在启动器进程内运行，拥有启动器权限，请勿提交恶意或越权代码。

## 纯 Java 源码构建

本仓库同步了 `plugin-api/`、`scripts/build-plugin.sh`、`scripts/ggbond-plugin-mcp.py` 供社区作者使用。
把源码放到 `sources/<id>/` 后执行：

```bash
bash scripts/build-plugin.sh sources/<id> plugins/<id>/<id>-1.0.0.jar
```

注意：社区目录只收录社区投稿，**不包含官方插件**；官方插件在 `qianxingbuyiyu/ggbond-plugin-market`。
