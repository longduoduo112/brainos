# 第二大脑通用内核 · 标准 MCP Tools 与 REST API 接口契约（v1.0）

> **定位**：无论研发最终评估采用「CLI + MCP」「本地轻量 Web 控制台 + MCP」还是「三明治分层架构」，建议将第二大脑内核能力统一抽象为以下 **14 个标准接口**（同时以 **MCP Tools** 暴露给本机 AI 宿主，以 **HTTP REST API** 暴露给本地前端界面及受控外部 Bot）。
> **安全底线**：所有接口在内核代码层强制执行三级隐私硬隔离（`private` 永不返回、`internal` 面向外部受众硬拦截）与权限边界，绝不依赖调用方大模型自觉遵守。

---

## 一、检索、备料与主动伴随接口（只读 · 5 个）

### 1. `brain_search` · `POST /api/v1/search`
- **用途**：混合检索知识卡片（中文词面 + Embedding 向量 + `trigger_queries` + `author_or_speaker` + 1-Hop 双链扩召），自动排除 `status ∈ {draft, candidate, superseded, archived}` 与 `privacy == private`。
- **请求参数**：
  ```json
  {
    "query": "小团队做业务AI化怎么防踩坑",
    "scene": "业务诊断",            // 可选："对外答疑" | "业务诊断" | "写作备料"
    "audience": "internal",        // 必填："owner" | "internal" | "public"（public 自动过滤 internal 卡）
    "types": ["frameworks", "cases", "expressions"],
    "top_k": 8,
    "expand_1hop": true,           // 命中模型卡时自动一跳带出关联金句与案例
    "log_gap_if_empty": true       // 试跑传 false 防刷脏检索缺口日志
  }
  ```
- **返回结构**：
  ```json
  {
    "hits": [
      {
        "id": "c-20261201-xxx",
        "title": "卡片标题",
        "path": "03-知识卡片库/frameworks/xxx.md",
        "type": "frameworks",
        "subtype": "方法",
        "author_or_speaker": "主理人",
        "source_type": "自己",
        "trust": "原话",
        "privacy": "public",
        "quotable": true,
        "confirmed_by": "本人",
        "score": 0.89,
        "snippet": "命中的核心摘要",
        "not_suitable": "不适用边界",
        "linked_1hop": [{"id": "...", "title": "...", "type": "expressions", "quote": "..."}]
      }
    ],
    "gap_logged": false
  }
  ```

### 2. `brain_prepare_materials` · `POST /api/v1/prepare-materials`
- **用途**：面向写作、演讲、方案制作的一键跨层备料——自动打包「自我底色 + 现行核心认知立场 + 匹配的方法模型/带数字案例/锁定原话金句 + 表达风格指纹摘要」。
- **请求参数**：`{ "topic": "选题一句话", "scene": "写作备料", "audience": "owner", "include_style_fingerprint": true, "log_recall": true }`
- **返回结构**：包含 `profile_summary`、`core_stances[]`、`frameworks[]`、`cases[]`、`quotes[]`、`style_fingerprint_path` 及 `citations[]`（全部附带源文件路径与行号）。

### 3. `brain_read` · `GET /api/v1/doc?path=...&audience=internal`
- **用途**：按相对路径受控读取主库文件。
- **硬拦截**：路径命中密码、财务受限目录、YAML `privacy: private`，或 `audience == "public"` 但文档为 `internal` 时，一律返回 `403 Forbidden`（不返回正文、不记入遥测原文）。

### 4. `brain_pre_brief` · `POST /api/v1/pre-brief`
- **用途**：会前 / 诊断前 / 写前 1 秒生成《一页弹药简报》（纯确定性抽取，不编造库外内容）。
- **请求参数**：`{ "topic": "客户诊断议题或会议标题", "audience": "owner" }`
- **返回结构**：`{ "stances": [], "policy_highlights": [], "frameworks": [], "cases": [], "quotes": [], "markdown": "..." }`

### 5. `brain_audit_against_core` · `POST /api/v1/audit-draft`
- **用途**：下属方案 / 对外初稿预审官（对照核心认知、现行政策卡与失败反例输出冲突项）+ 去 AI 味规则校验（`check_draft`）。
- **请求参数**：`{ "draft_text": "待审文案或方案正文", "audience": "public", "check_policy": true, "check_ai_flavor": true }`
- **返回结构**：
  ```json
  {
    "verdict": "通过|需改口径后重交|方向冲突需老板重定",
    "policy_conflicts": [],
    "stance_conflicts": [],
    "historical_warnings": [],
    "ai_flavor_violations": [{"word": "咬合", "line": 12, "rule": "G7"}],
    "actionable_fixes": []
  }
  ```

---

## 二、对外答疑守卫接口（受控只读 · 1 个）

### 6. `brain_answer_guard` · `POST /api/v1/answer-guard`
- **用途**：供企微/飞书客服 Bot 或团队助手调用的 A/B/C 三档口径守卫。
- **硬约束**：
  - `audience == "public"` 时代码层先剔除全部 `internal / private / quotable: false` 卡片；
  - 凡 `confirmed_by == "自动入库"` 的卡片最高只允许判 B 档，严禁判 A 档；
  - 无依据、多卡冲突、涉未登记报价/退款/承诺强制判 C 档并自动写入 `检索缺口日志.md`。
- **请求参数**：`{ "question": "用户提问原文", "audience": "public", "channel": "wecom_bot" }`
- **返回结构**：`{ "tier": "A|B|C", "answer": "...", "citations": [], "escalate_reason": "" }`

---

## 三、受控写入、门禁与人审接口（Human-in-the-Loop · 4 个）

### 7. `brain_propose` · `POST /api/v1/proposals`
- **用途**：任何 AI 宿主或采集清洗流水线提交新知识卡、母卡补强、核心认知更新或战略异动候选，统一落盘至 `07-索引与自进化引擎/cleaned/`，**严禁直写 `01/02/03` 正式区**。
- **请求参数**：`{ "source_path": "...", "material_type": "...", "candidates": [/* 同 sliceSystemPrompt JSON 结构 */] }`
- **返回结构**：`{ "batch_id": "2026-12-14-001", "accepted_for_review": 4, "precheck_warnings": [] }`

### 8. `brain_gatekeeper_check` · `POST /api/v1/gatekeeper/check`
- **用途**：运行 G1–G8 确定性代码门禁（支持对单批候选预览检查，或对全库执行健康检查）。
- **请求参数**：`{ "scope": "all | batch", "batch_id": "" }`
- **返回结构**：`{ "passed": true, "exit_code": 0, "errors": [], "warnings": [], "summary": {"total_cards": 128} }`

### 9. `brain_commit_proposal` · `POST /api/v1/proposals/{batch_id}/commit`
- **用途**：主理人在前端或 CLI 确认审批项后，执行 **4 步入库原子事务**（落盘 Markdown + 写双向图谱边与反链 + 刷向量与可读索引 + 回写源文状态与审计日志）。提交前强制重跑 `G1–G8` 门禁，失败整体回滚。
- **请求参数**：`{ "approved_ids": ["cand-1", "cand-3"], "rejected_ids": ["cand-2"], "edits": {"cand-3": {"privacy": "internal"}} }`
- **返回结构**：`{ "committed": 2, "updated_files": [], "rollback_token": "txn-20261214-xxx" }`

### 10. `brain_rollback_commit` · `POST /api/v1/commits/{rollback_token}/rollback`
- **用途**：支持一键撤销最近一次误确认入库操作，恢复受影响 Markdown 与索引状态。

---

## 四、多源采集、外部联邦与遥测运维接口（4 个）

### 11. `brain_harvest_run` · `POST /api/v1/harvest/run`
- **用途**：触发六源增量采集与轻洗、外部产出扫描、落盘实证同步与战略对齐雷达（支持分源与 `dry_run`）。
- **请求参数**：`{ "sources": ["feishu_minutes", "feishu_groups", "local_agents", "dropzone", "external_workspaces"], "days": 7, "dry_run": false }`
- **返回结构**：`{ "raw_added": 5, "raw_updated": 2, "workspaces_scanned": 3, "radar_alerts": 1, "errors": [] }`

### 12. `brain_workspace_manage` · `POST /api/v1/workspaces/{action}`
- **用途**：管理外部独立项目工作区联邦登记（`action ∈ {discover, register, scan, status, unregister}`）。`register` 时自动校验允许路径并在外部工作区 `AGENTS.md` 安全写入受控桥接块。
- **请求参数（`register`）**：`{ "id": "proj-web", "name": "官网工程", "agent": "Codex", "project_slug": "marketing", "workspace_path": "...", "output_dirs": ["outputs"], "approved_dir": "approved", "skills": ["product-brief-copy"], "stage": "active" }`

### 13. `brain_telemetry_log` & `GET /api/v1/telemetry/dashboard`
- **用途**：记录三埋点价值事件（`recall / evolution / output`）与拉取双波段认知心电图、工时杠杆账本及潜藏好卡唤醒数据。
- **请求参数（`log-output`）**：`{ "output_type": "article|deck|proposal|poster", "title": "交付成品名", "path": "...", "used_cards": ["c-xxx"], "saved_hours": 3.5 }`

### 14. `brain_health_audit` · `GET /api/v1/health`
- **用途**：执行每周/即时综合体检：返回全库卡数分布、G1–G8 门禁状态、积压未审候选数、核心认知 `⬜` 留白数、高频未核原话预警清单及 0 命中检索缺口 Top 10。
