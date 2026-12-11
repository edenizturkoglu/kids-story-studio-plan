# 04 · Data model (SQLite)

Rows in SQLite; files in the `Storage` port. Every table has `workspace_id` from day one (tenant boundary), even if there is one family.

```sql
CREATE TABLE workspace (id TEXT PRIMARY KEY, name TEXT, timezone TEXT DEFAULT 'Europe/Istanbul',
  child_data_consent INTEGER DEFAULT 0, created_at TEXT);
CREATE TABLE member (id TEXT PRIMARY KEY, workspace_id TEXT, email TEXT, role TEXT CHECK (role IN ('owner','viewer')),
  pass_hash TEXT, created_at TEXT);

CREATE TABLE project (id TEXT PRIMARY KEY, workspace_id TEXT, title TEXT,
  format TEXT CHECK (format IN ('9:16','16:9','1:1')), font_id TEXT, language TEXT DEFAULT 'tr', created_at TEXT);

CREATE TABLE asset (id TEXT PRIMARY KEY, workspace_id TEXT, project_id TEXT,
  role TEXT CHECK (role IN ('background','character','prop','voice','music')),
  version INTEGER, key_original TEXT, key_rectified TEXT, key_cutout TEXT, key_mask TEXT,
  sha256 TEXT, meta JSON, created_at TEXT);

CREATE TABLE rig (id TEXT PRIMARY KEY, workspace_id TEXT, asset_id TEXT, version INTEGER,
  skeleton TEXT, data JSON, sha256 TEXT, created_at TEXT);          -- data passes rig.schema.json

CREATE TABLE story (id TEXT PRIMARY KEY, workspace_id TEXT, project_id TEXT, version INTEGER,
  text TEXT, safety JSON, created_at TEXT);

CREATE TABLE script (id TEXT PRIMARY KEY, workspace_id TEXT, story_id TEXT, version INTEGER,
  data JSON, sha256 TEXT, source TEXT CHECK (source IN ('llm','user_edit')), created_at TEXT);

CREATE TABLE run (id TEXT PRIMARY KEY, workspace_id TEXT, project_id TEXT,
  state TEXT CHECK (state IN ('queued','running','waiting_approval','done','failed','cancelled')),
  stage TEXT, error TEXT, created_at TEXT, updated_at TEXT);

CREATE TABLE stage_output (run_id TEXT, stage TEXT, scene_id TEXT, input_hash TEXT, output_key TEXT,
  output_sha256 TEXT, created_at TEXT, PRIMARY KEY (run_id, stage, scene_id));

CREATE TABLE approval (id TEXT PRIMARY KEY, workspace_id TEXT, project_id TEXT,
  gate TEXT CHECK (gate IN ('rig','script','voice','final')), target_id TEXT, sha256 TEXT,
  decision TEXT CHECK (decision IN ('approved','rejected')), note TEXT, decided_by TEXT, created_at TEXT);

CREATE TABLE job (id TEXT PRIMARY KEY, workspace_id TEXT, kind TEXT, payload JSON,
  state TEXT, attempts INTEGER DEFAULT 0, lease_until TEXT, idempotency_key TEXT UNIQUE,
  created_at TEXT, updated_at TEXT);           -- max 3 attempts, then dead letter

-- Budget (see 08-budget-guard.md)
CREATE TABLE spend_ledger (id TEXT PRIMARY KEY, workspace_id TEXT, run_id TEXT, port TEXT, adapter TEXT,
  model TEXT, request_hash TEXT, reserved_usd REAL, actual_usd REAL,
  state TEXT CHECK (state IN ('reserved','settled','released','unknown')), day TEXT, created_at TEXT);
CREATE TABLE spend_cap (scope TEXT, scope_id TEXT, period TEXT CHECK (period IN ('hour','day','month')),
  usd REAL, PRIMARY KEY (scope, scope_id, period));
CREATE TABLE kill_switch (scope TEXT, scope_id TEXT, on_since TEXT, reason TEXT, PRIMARY KEY (scope, scope_id));

-- Audit
CREATE TABLE model_call_log (id TEXT PRIMARY KEY, run_id TEXT, task TEXT, adapter TEXT, model TEXT,
  ok INTEGER, attempt INTEGER, usage JSON, error TEXT, created_at TEXT);
```

Storage keys: `ws/<workspace>/proj/<project>/<kind>/<id>@<version>.<ext>`.
Preview frames and caches are disposable; originals, rigs, scripts and final MP4s are kept.
