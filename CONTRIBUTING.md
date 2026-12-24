# 投稿指南

1. Fork 仓库，新建分支。
2. 将插件放到 `plugins/<id>/<id>-<version>.jar`。一个 JAR 只声明一个
   `LauncherPlugin` 实现。
3. 更新 `index.json`（保持 JSON 合法，按原有缩进），填入 `jar`、`sha256`、`size`、`version`。
4. 运行本地校验：
   ```bash
   python3 - <<'PY'
   import json, hashlib, os
   cat = json.load(open('index.json', encoding='utf-8'))
   for p in cat['plugins']:
       raw = open(p['jar'], 'rb').read()
       assert len(raw) == p['size'], p['id'] + ' size mismatch'
       assert hashlib.sha256(raw).hexdigest() == p['sha256'], p['id'] + ' sha256 mismatch'
   print('ok', len(cat['plugins']), 'plugins')
   PY
   ```
5. 提交 PR，等待维护者审核后合并。合并后启动器的社区仓库即可看到你的插件。
