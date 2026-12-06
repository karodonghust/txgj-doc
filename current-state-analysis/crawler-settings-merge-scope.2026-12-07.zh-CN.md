# 爬虫设置合并前范围核对 · 2026-12-07

status: blocked  
owner: backend  
scope: 三仓库固定提交核对与爬虫差异审阅  
changed: 仅新增本报告。  
evidence: fetch 后核对来源分支，并比较 5adb269 相对其父提交与相对爬虫主分支的完整差异，两份输出一致。  
not_run: 合并后核心、渲染、类型检查、Python 配置测试及审计页中英文浏览器核对。  
risks_or_stop_conditions: 票据要求发现其他文件即停止。tools/crawler_config.py 额外新增 54 行，承担 ERP 配置读取、进程内缓存和失败回退，且 llm_client.py 导入了这里的新函数。删去这一文件的改动会使该导入失败。需要负责人决定是否将它纳入合并范围。

## 合并提交表

|目标|固定提交|本次合并提交|
|---|---|---|
|应用 rebuild/schools|499fadb、97ab97f|未执行|
|文档 main|e92b8d4|未执行|
|爬虫 main|5adb269|范围核对时停止|

本次执行测试 0 项。通过、失败、跳过均无运行计数。未部署。

## git diff --stat

```text
 .../apps/crawler/tools/crawler_config.py           | 54 +++++++++++++++++++
 .../apps/crawler/tools/llm_client.py               | 14 +++--
 .../apps/crawler/tools/test_erp_llm_config.py      | 60 ++++++++++++++++++++++
 3 files changed, 125 insertions(+), 3 deletions(-)
```

## 5adb269 完整 diff

```diff
diff --git a/hk-school-platform/apps/crawler/tools/crawler_config.py b/hk-school-platform/apps/crawler/tools/crawler_config.py
index 6d08258..6324859 100644
--- a/hk-school-platform/apps/crawler/tools/crawler_config.py
+++ b/hk-school-platform/apps/crawler/tools/crawler_config.py
@@ -3,6 +3,11 @@ from __future__ import annotations
 import json
 import os
 import re
+from functools import lru_cache
+from threading import Lock
+from urllib.parse import urlsplit
+
+import requests
 from datetime import datetime, timezone
 from pathlib import Path
 from typing import Any
@@ -77,8 +82,57 @@ def load_school_registry(path: Path | None = None) -> dict[str, Any]:
     return data if isinstance(data, dict) else {}
 
 
+_config_lock = Lock()
+_REMOTE_FIELDS = (
+    "enabled", "provider", "base_url", "model", "review_model", "reasoning_effort",
+    "timeout_seconds", "max_output_tokens", "usage_policy", "api_key",
+)
+
+
+@lru_cache(maxsize=1)
+def _read_erp() -> dict[str, Any] | None:
+    values = dotenv_values(CRAWLER_ROOT / ".env")
+    url = values.get("ERP_CRAWLER_CONFIG_URL")
+    token = values.get("ERP_CRAWLER_CONFIG_TOKEN")
+    if not url or not token:
+        return None
+    # Cache the fallback decision too, so concurrent prompts use one configuration.
+    try:
+        target = urlsplit(url)
+        if target.scheme != "https" and not (
+            target.scheme == "http" and target.hostname in {"localhost", "127.0.0.1", "::1"}
+        ):
+            raise ValueError("invalid ERP URL")
+        with requests.get(url, headers={"Authorization": f"Bearer {token}"},
+                          timeout=5, allow_redirects=False) as response:
+            if response.status_code != 200:
+                raise ValueError("configuration unavailable")
+            data = response.json()
+        if not isinstance(data, dict) or not all(field in data for field in _REMOTE_FIELDS):
+            raise ValueError("invalid configuration")
+        if data["provider"] not in {"openai", "anthropic"} or not isinstance(data["enabled"], bool):
+            raise ValueError("invalid configuration")
+        if not all(isinstance(data[k], str) and data[k] for k in ("base_url", "model", "api_key")):
+            raise ValueError("invalid configuration")
+        return {field: data[field] for field in _REMOTE_FIELDS}
+    except (requests.RequestException, ValueError, TypeError):
+        append_jsonl({
+            "time": utc_now_iso(), "event": "erp_config_unavailable", "fallback": "local",
+        }, CRAWLER_ROOT / "logs/llm_calls.jsonl")
+        return None
+
+
+def remote_llm_settings() -> dict[str, Any] | None:
+    with _config_lock:
+        return _read_erp()
+
+
 def load_llm_config(path: Path | None = None) -> dict[str, Any]:
     config = load_json(path or config_path("llm_config.json"), {})
+    remote = remote_llm_settings()
+    if remote is not None:
+        public = {k: v for k, v in remote.items() if k != "api_key"}
+        return {**{k: v for k, v in config.items() if k != "reasoning"}, **public}
     if not config:
         return config
     values = dotenv_values(CRAWLER_ROOT / ".env")
diff --git a/hk-school-platform/apps/crawler/tools/llm_client.py b/hk-school-platform/apps/crawler/tools/llm_client.py
index 91cd5f0..28e7276 100644
--- a/hk-school-platform/apps/crawler/tools/llm_client.py
+++ b/hk-school-platform/apps/crawler/tools/llm_client.py
@@ -14,9 +14,9 @@ import requests
 from dotenv import dotenv_values
 
 try:
-    from crawler_config import CRAWLER_ROOT, append_jsonl, load_llm_config, utc_now_iso
+    from crawler_config import CRAWLER_ROOT, append_jsonl, load_llm_config, remote_llm_settings, utc_now_iso
 except ModuleNotFoundError:
-    from tools.crawler_config import CRAWLER_ROOT, append_jsonl, load_llm_config, utc_now_iso
+    from tools.crawler_config import CRAWLER_ROOT, append_jsonl, load_llm_config, remote_llm_settings, utc_now_iso
 
 
 class LlmConfigError(RuntimeError):
@@ -35,6 +35,11 @@ def load_project_env() -> dict[str, str]:
 
 def resolve_llm_config(config_path: Path | None = None) -> dict[str, Any]:
     config = load_llm_config(config_path)
+    remote = remote_llm_settings()
+    if remote is not None:
+        if not remote["enabled"]:
+            raise LlmConfigError("LLM is disabled in config")
+        return {**{k: v for k, v in config.items() if k != "reasoning"}, **remote}
     if not config:
         raise LlmConfigError("LLM config is missing")
     if not config.get("enabled", False):
@@ -67,6 +72,9 @@ def resolve_llm_config(config_path: Path | None = None) -> dict[str, Any]:
 
 def redacted_config(config_path: Path | None = None) -> dict[str, Any]:
     config = load_llm_config(config_path)
+    remote = remote_llm_settings()
+    if remote is not None:
+        config = {**config, **remote}
     provider = config.get("provider", "")
     default_env = "ANTHROPIC_API_KEY" if provider == "anthropic" else "OPENAI_API_KEY"
     api_key_env = config.get("api_key_env", default_env)
@@ -75,7 +83,7 @@ def redacted_config(config_path: Path | None = None) -> dict[str, Any]:
         "enabled": config.get("enabled", False),
         "provider": provider,
         "api_key_env": api_key_env,
-        "api_key_present": bool(api_key),
+        "api_key_present": bool(config.get("api_key") or api_key),
         "base_url": config.get("base_url", ""),
         "endpoint": config.get("endpoint", ""),
         "model": config.get("model", ""),
diff --git a/hk-school-platform/apps/crawler/tools/test_erp_llm_config.py b/hk-school-platform/apps/crawler/tools/test_erp_llm_config.py
new file mode 100644
index 0000000..1aafc6b
--- /dev/null
+++ b/hk-school-platform/apps/crawler/tools/test_erp_llm_config.py
@@ -0,0 +1,60 @@
+import json
+from concurrent.futures import ThreadPoolExecutor
+from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
+from threading import Thread
+
+import pytest
+
+import llm_client as client
+
+
+@pytest.mark.parametrize("status", [200, 404, 503])
+def test_erp_configuration_is_read_once_and_logs_are_redacted(tmp_path, monkeypatch, status):
+    hits = []
+    key = "synthetic-secret-value"
+    token = "synthetic-config-token"
+    remote = dict(enabled=True, provider="openai", model="remote", review_model="review",
+                  reasoning_effort=None, timeout_seconds=60, max_output_tokens=300,
+                  usage_policy={}, base_url="https://example.invalid", api_key=key)
+
+    class Handler(BaseHTTPRequestHandler):
+        def do_GET(self):
+            hits.append(self.headers.get("Authorization"))
+            self.send_response(status)
+            self.end_headers()
+            self.wfile.write(json.dumps(remote).encode())
+
+        def log_message(self, *args):
+            pass
+
+    server = ThreadingHTTPServer(("127.0.0.1", 0), Handler)
+    thread = Thread(target=server.serve_forever, daemon=True)
+    thread.start()
+    try:
+        env = dict(ERP_CRAWLER_CONFIG_URL=f"http://127.0.0.1:{server.server_port}/config",
+                   ERP_CRAWLER_CONFIG_TOKEN=token, OPENAI_API_KEY="local-synthetic-key")
+        monkeypatch.setattr(client, "load_project_env", lambda: env)
+        monkeypatch.setattr(client, "CRAWLER_ROOT", tmp_path)
+        import crawler_config
+        monkeypatch.setattr(crawler_config, "CRAWLER_ROOT", tmp_path)
+        (tmp_path / ".env").write_text("\n".join(f"{k}={v}" for k, v in env.items()))
+        monkeypatch.delenv("LLM_MODEL", raising=False)
+        config = tmp_path / "llm_config.json"
+        config.write_text(json.dumps(dict(enabled=True, provider="openai", model="local")))
+        crawler_config._read_erp.cache_clear()
+        with ThreadPoolExecutor(4) as pool:
+            results = list(pool.map(client.resolve_llm_config, [config] * 4))
+        assert hits == ["Bearer " + token]
+        assert all(r["model"] == ("remote" if status == 200 else "local") for r in results)
+        assert key not in json.dumps(client.redacted_config(config))
+        log = tmp_path / "logs/llm_calls.jsonl"
+        if status == 200:
+            assert not log.exists()
+        else:
+            assert len(log.read_text().splitlines()) == 1
+            assert all(s not in log.read_text() for s in [key, token, "local-synthetic-key"])
+    finally:
+        server.shutdown()
+        server.server_close()
+        thread.join()
+        crawler_config._read_erp.cache_clear()
```
