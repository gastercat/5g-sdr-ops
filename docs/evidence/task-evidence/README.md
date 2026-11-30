# Task Evidence Harness（TEH）v0.1

狀態：`PROTOCOL v0.1 / EVIDENCE-ONLY`

## 目的

Task Evidence Harness（TEH）保存 Agent／Codex task 中具決策價值、但可能隨 task context
消失的 execution provenance。單筆紀錄稱為 Task Evidence Record（TER）。TEH 用來維持
Task → Evidence → Claim 的可追溯性，並避免 [`PROGRESS.md`](../../../PROGRESS.md) 兼任
Evidence Database。

TEH **不是** Current State、Authority Register、Runtime controller 或 authorization mechanism。
收錄 evidence 不會自行核准 claim、變更 canonical knowledge 或授權任何後續操作。

## Knowledge Surface 分工

| Surface | 責任 | 不負責 |
| --- | --- | --- |
| `PROGRESS.md` | Current state、delta、stop point、next gate | 長期 evidence database |
| Conversation SoE | Conversation、decision、historical rationale provenance | 自動形成 Repo current truth |
| TEH | Agent-task execution provenance 與 evidence directness | Current State、authority adjudication |
| Canonical docs | Project 目前接受的 architecture、decision、limitation、procedure 或 state | 保存完整 task transcript |

Canonical 入口包括 [`Architecture Overview`](../../architecture-overview.md)、
[`Decision Register`](../../decision-register.md) 與
[`Known Limitations`](../../known-limitations.md)。Evidence 若要改變其中任何 claim，仍需適用
scope、authority adjudication 與 Human Review。

## Protocol Invariants

- **TEH-01：**Evidence preservation != authority adjudication。
- **TEH-02：**Task completed != claim validated。
- **TEH-03：**Codex summary != independent corroboration of the same underlying raw evidence。
- **TEH-04：**Missing from Repo != never historically observed。
- **TEH-05：**Historical evidence != current Runtime truth。
- **TEH-06：**TER 不得保存 Secret、credential 或受保護敏感內容。
- **TEH-07：**保留 material literal observations，但不複製完整 task transcript 或大型 raw logs。

## TER Creation Gate

下列情況應建立 TER：

- Task 產生會影響 canonical project claim 的 Runtime evidence。
- 重要 Git／Repo provenance 沒有其他 durable surface。
- Task 執行需要日後追溯的 controlled mutation。
- Task 驗證或否證 Current State。
- Task 產生 backup、recovery 或 deployment evidence。
- Material evidence 否則只存在於 Agent task context。

下列情況通常不需要 TER：brainstorming、explanation-only、planning-only 且無 execution
evidence，或可由 Git 完整重建的 trivial docs change。

## Record Vocabulary

| Dimension | Allowed values | Boundary |
| --- | --- | --- |
| Evidence type | `COMMAND_OUTPUT`、`LOG`、`SCREENSHOT`、`GIT`、`FILE_ARTIFACT`、`HUMAN_OBSERVATION`、`CODEX_REPORT` | Type 不代表 authority |
| Directness | `PRIMARY`、`REPORTED` | Summary 不可把 `REPORTED` 升成 `PRIMARY` |
| Record claim status | `OBSERVED`、`REPORTED_ONLY`、`NOT_FOUND_IN_THREAD` | 只描述 record 內 evidence |

TER 不得使用 `AUTHORITATIVE`、`OWNER_ACCEPTED`、`CANONICAL` 或 `CURRENT_TRUTH` 作為
record claim status。Authority 與 canonicalization 必須在 TEH 外依 project governance 裁定。

## Minimal Workflow

1. 記錄 task identity、authorization boundary 與當時 Repo context；未知值明列 `UNKNOWN`。
2. 只保存足以支撐 claim 的 literal observation、artifact pointer 與 limitation。
3. 標示 evidence type、directness、confidence 與 source location。
4. 對同一 raw evidence 的重疊報告去重，不把摘要重複視為 corroboration。
5. 排除 credential、subscriber data、private key、完整敏感 config 與大型 logs。
6. 由 TEH 外的 Human Review 決定 claim 是否進入 canonical surface。

## Files

- [`2026-09-09-starlink-dtc-luna-experiment.yaml`](2026-09-09-starlink-dtc-luna-experiment.yaml)：
  兩個 Luna worker 的實際參與、Starlink reference-case 整合與來源限縮；僅文件研究實驗，
  不改變 NTN lifecycle 或授權實作。
- [`TASK_EVIDENCE_RECORD_TEMPLATE.yaml`](TASK_EVIDENCE_RECORD_TEMPLATE.yaml)：TER v0.1
  通用最小 template。
- [`lab01-recovery-workstream.yaml`](lab01-recovery-workstream.yaml)：兩份重疊 historical
  recovery records 去重後的初始 TER；不代表 current Runtime state。
- [`2026-08-24-lab01-current-truth-runtime-recovery.yaml`](2026-08-24-lab01-current-truth-runtime-recovery.yaml)：
  2026-08-24 fresh Host／Network observation、bounded attach recovery、post-attach error boundary、
  final process stop 與 temporary sample-plane cleanup evidence；不授權下一次 Runtime。
- [`2026-08-30-lab01-ev2-part8-runtime-usb-incident.yaml`](2026-08-30-lab01-ev2-part8-runtime-usb-incident.yaml)：
  2026-08-30 EV-1 clean-source build、EV-2 R0–R6 bounded Runtime evidence、R5 ICMP failure、
  USB physical-link incident、same-port replug recovery 與 120-second controlled non-reproduction；
  不將 USB incident 視為 R5 的已證明 root cause，亦不授權 R5A。
- [`2026-09-25-lab02-b1-core-runtime-bring-up.yaml`](2026-09-25-lab02-b1-core-runtime-bring-up.yaml)：
  Lab02 B.1 preflight、temporary UE PCAP-path preparation 與 srsmbms 啟動失敗 evidence；
  B.1 `LAB02_B1_BLOCKED_RUNTIME`，未啟動 EPC/eNB/UE，不代表 attach 或 current Runtime 狀態。
- [`2026-09-26-lab02-b3d-sib13-mcch-mtch.yaml`](2026-09-26-lab02-b3d-sib13-mcch-mtch.yaml)：
  Lab02 B.3D finalized UE MAC PCAP 的 SIB13、MCCH、MTCH bounded decode observations；保留
  screenshot 與 transcribed Frame 22 observation 的來源差異，不授權新的 Runtime。
- [`2026-09-26-lab02-b3d1-dlt149-decoder-compatibility.yaml`](2026-09-26-lab02-b3d1-dlt149-decoder-compatibility.yaml)：
  Lab02 B.3D.1 DLT 149／PKTAP initial decoder behavior、User DLT 149 → UDP 與 `mac_lte_udp`
  recovery，及 MTCH RLC preference；不把 decoder dispatch 問題泛化成舊格式相容性結論。
- [`2026-09-26-lab02-teaching-extension-runtime.yaml`](2026-09-26-lab02-teaching-extension-runtime.yaml)：
  Human-supplied Lab02 Teaching Extension Runtime、multicast recovery 與 FFmpeg/MPEG-TS/H.264
  decode observations；後續 Human-supplied screenshot 建立 bounded visible playback，並保留
  stream decode degraded、bitrate causality 未建立及照片未存入 Repo 的 provenance 限制。
- [`2026-09-26-lab02-sample-plane-usb-incident.yaml`](2026-09-26-lab02-sample-plane-usb-incident.yaml)：
  Human-supplied Sample Plane loss/recovery 與 Linux2 USB Ethernet disconnect/re-enumeration
  evidence；NetworkManager 為後續 reactivation，底層 USB disconnect cause 未定位。
- [`2026-10-22-pre-lab03-track-a-evidence.yaml`](2026-10-22-pre-lab03-track-a-evidence.yaml)：
  10/22 取證、保存 IQ 的離線重算、LTE detector 合成測試的停止點，以及 Track A DSP
  Candidate 的跨平台驗證與限制。
- [`2026-10-29-g3-3h-preflight-rx-mock.yaml`](2026-10-29-g3-3h-preflight-rx-mock.yaml)：
  Non-TX 預檢與 OTA 設定來源更正、RX-only 歷史摘要來源、B0.6 負向測試及後續
  集中式 Mock Candidate 的驗證範圍。
- [`2026-11-12-lab03-b210-ota-baseline-split-dup.yaml`](2026-11-12-lab03-b210-ota-baseline-split-dup.yaml)：
  Lab03 B210 OTA 下行隨發射增益的分段觀察、一次 Attach 與雙向 ICMP、OTA 單路 Baseline，
  以及應用層 Split／Duplication 量測；不含 PDCP 層實作，不建立 Owner 驗收或後續 Runtime 授權。
- [`2026-11-16-ai-dualpath-ota-policy-comparison.yaml`](2026-11-16-ai-dualpath-ota-policy-comparison.yaml)：
  路徑 A（LTE OTA）逐封包 RTT 重錄一次、七種雙路徑策略於 OTA 上各 3 輪，以及重播該紀錄的離線比較；
  路徑 B 的類 LEO 特性為傳送端模擬，路徑 A 未劣化，不展示自適應策略的效益，也不建立 Owner 驗收。
- [`2026-11-19-lab04-tailcat-security-lens.yaml`](2026-11-19-lab04-tailcat-security-lens.yaml)：
  組內稱 Lab04 的 Tailcat Security Lens 選項 A：控制端 Mac 上的本地 DERP、loopback 明文與外層加密的
  側錄對照、`--allow` 存取控制，以及以暫時 nftables 規則強制只走 relay、明文 relay 下可見公鑰但不可見內容的
  T8 補做；不涉及 RF，也不建立 Owner 驗收。
- [`2026-11-26-ai-dualpath-netem-schedule.yaml`](2026-11-26-ai-dualpath-netem-schedule.yaml)：
  `netem_schedule.py` 在 Linux2 的第一次執行：dummy 介面上的中斷清理與拒絕覆蓋，以及 `tun_srsue` 上的
  固定遺失與時變排程（`INJECTED_IP`），以及同日新版工具的重新驗證（結束狀態、清理與 `tc qdisc change` 沿用參數的行為）；
  沒有執行策略比較，也不建立 Owner 驗收。
- [`2026-11-27-ai-dualpath-netem-policy-comparison.yaml`](2026-11-27-ai-dualpath-netem-policy-comparison.yaml)：
  七種雙路徑策略在同一個 netem 長排程下各跑三輪（路徑 A `INJECTED_IP`、路徑 B `SIMULATED`），結果依階段拆分；
  包含 gemodel 重設的預檢與執行前 Linux2 USB 管理網卡掉線的紀錄；不是 OTA 結果，也不建立 Owner 驗收。
- [`2026-11-27-ai-dualpath-netem-p0-reanalysis.yaml`](2026-11-27-ai-dualpath-netem-p0-reanalysis.yaml)：
  以配對 block bootstrap 離線重新分析同一批比較資料，修正「自適應策略接近全部複製」的說法；不是新的量測。
- [`2026-11-27-ai-dualpath-p2-channel-rlf.yaml`](2026-11-27-ai-dualpath-p2-channel-rlf.yaml)：
  P2 以 srsue channel emulator 的週期性中斷探測：50 ms 下行中斷即觸發 RLF、移除後需重啟 Runtime 才恢復，
  沒有執行策略比較；UE 原始紀錄未保存。
- [`2026-11-30-ai-dualpath-poster-analyses.yaml`](2026-11-30-ai-dualpath-poster-analyses.yaml)：
  決賽海報與講稿使用的離線分析：整個循環的配對比較與 Pareto、控制器反應的時間序列、輕度階段只走 A 的遲到原因、
  LinUCB 成本掃描，以及 30 ms 與成本 0.1 的來源；不是新的量測。
