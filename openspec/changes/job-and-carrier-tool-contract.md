---
title: Make the process job and carrier tools match the REST API
type: fix
session: 362ecf05
status: proposed
---

# 讓製程工作與載具工具對得上 REST API

## 變更內容

以 go-factory-io 模擬器實測：

1. `manage_process_job(action="status", job_id="PJ-404")` 回的是整台設備的狀態，`job_id` 沒有用到，也不會說該工作不存在。模型會把設備狀態當成工作狀態回答使用者。
2. `manage_process_job` 與 `manage_carrier` 送出的 `PJ-START`、`CARRIER-BIND` 等指令，模擬器沒有註冊，一律回 `INVALID_COMMAND`。README 的示範句「Start process job PJ-001」照做不會成功。
3. `action` 是任意字串，`"dance"` 也會送出 `PJ-DANCE`。
4. 指令被設備拒絕時回應仍是 `success: true`，要看 `status` 才知道失敗。

做法：`action` 改為 `Literal`；拿掉 `status` 動作，或等上游提供工作查詢端點再接；`status` 不是 `OK` 或 `ACK_FINISH_LATER` 時回工具錯誤；README 註明這兩個工具需要設備端註冊對應指令。

## 影響範圍

- `server.py`、`README.md`。
- 工具參數的 schema 會變，依 CLAUDE.md 要比對工具清單。

## UI規格

無畫面變更。

## 測試計畫

- 以 in-memory `fastmcp.Client` 列出 10 個工具並比對 schema，只有 `action` 欄位不同。
- 對本機模擬器：不合法的 `action` 不會送出請求；`INVALID_COMMAND` 顯示為工具錯誤。
