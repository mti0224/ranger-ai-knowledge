# Line Rangers 數據分析EP.80 || 貫穿率與抗性之間的關係！ ||

- 影片 ID：`RrU1xIHzeXo`
- 發布 UTC：2025-07-23T11:19:58Z（字幕匯出 manifest；YouTube video_info 未另核對）
- 語言：zh-TW
- 來源：https://www.youtube.com/watch?v=RrU1xIHzeXo
- 原始字幕：[SRT](../raw_srt/2025-07-23_RrU1xIHzeXo_zh-TW.srt)
- SHA-256：`2701f49b7fcdb3f5eaac03a49f0d0cdfe7eaf2be888deb5030b607e515ebc7b2`
- Git blob SHA：`75d82f0eead806fff29a508da03d4180879a89d1`
- 字幕共 234 cues，完整通讀。
- 狀態：初步分析。作者評價、實戰觀察限於當時情境；未提供的練度、裝備、隊伍、段位或月間加成不推定。

## 技能貫穿與技抗：影片模型及後續原生查核
- 【影片試算，cue 1–72】忽略其他修正時，有效承傷量為 HP÷(1−R)。技抗 50% 可承受 2 倍、95% 為 20 倍；HP 100 在 95% 技抗下，原始傷害 2000 恰好耗盡 HP，不代表尚可存活。
- 【原生查核，cue 89–166】影片並列直接扣除與比例減少，當時未定案。依[原生機制查核](../mechanics_verification.md)一般分支 `R=clamp(max(0,R0−P)+B,0,0.97)`，貫穿先扣 UnitData 抗性，再合併其他修正，不採乘法。假設 B=0、貫穿 20.4%，95%→74.6%、70%→49.6%，相同基礎傷害下分別為原本 5.08、1.68 倍。特殊模式及各詞條歸類仍待確認。
- 【降抗不是貫穿，cue 73–88】影片以守護者技抗 95% 降至 65% 示範 7 倍差距，並非所有守護者的實測。豐饒芭斯特潔西卡 `u1239h-jessica` 的 `sk1239_jessica` 有降技抗 30% 10 秒；影片未明示進化。原生 GUARDIAN 分支排除貫穿，不能直接套用貫穿倍率。
- 【配裝比較，cue 167–234】荒野狂徒部長 `u1433h-boss` 的 `hsk1433_boss` 為 3300%。[銀魂簡報](../equipment_knowledge/2024_12月銀魂裝備分析.md)的 [GT] 土方特製 `eq_2412_acc_18` 最高 +1200%，單看技能倍率為 4500÷3300≈1.36。影片假設暗屬貫穿飾品並忽略其餘差異，不能據此斷言任何敵人都適合換裝。

## 資料對照與限制
RangerBook 2026-12-25 現行資料 `fe453438f821`：[rangers.json](https://github.com/mti0224/rangerbook/blob/fe453438f82114580636ed96f57a07cc5c09ad0f/res/v2/rangers.json)、[abilities.json](https://github.com/mti0224/rangerbook/blob/fe453438f82114580636ed96f57a07cc5c09ad0f/res/v2/abilities.json)、[equipment.json](https://github.com/mti0224/rangerbook/blob/fe453438f82114580636ed96f57a07cc5c09ad0f/res/v2/equipment.json)、[official.json](https://github.com/mti0224/rangerbook/blob/fe453438f82114580636ed96f57a07cc5c09ad0f/res/v2/locales/official.json)。現行欄位比對不代表歷史版本或實機行為已核實。
