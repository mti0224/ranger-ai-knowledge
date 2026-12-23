# Line Rangers-觀眾投稿EP.599 || 梅宮一－體力為攻擊的新機制！ || @cute-cat3120

- 影片 ID：s1efKmTFees
- 發布 UTC：2026-05-30T12:43:51Z（使用者提供的匯出 manifest 與 S3 紀錄）
- 語言：zh-TW
- 來源：https://www.youtube.com/watch?v=s1efKmTFees
- 原始字幕：[2026-05-30_s1efKmTFees_zh-TW.srt](../raw_srt/2026-05-30_s1efKmTFees_zh-TW.srt)
- 原文 SHA-256：`d6870a5a5ac4597273041f4751a2e8ac6bea8da547d86aba11c50209363c5654`
- Git blob SHA：`5c07d0ebfaff96b557629ad2e461244912d84682`
- 狀態：已初步分析（歷史資訊，非現行評價）

## 可重用知識

- 絕對的大哥 梅宮 一 u1604h-uh：現行資料攻23,390、體220,100、礦930、站位70（字幕370，非同日快照；不能混用技能範圍350/360）。攻擊 sk1604_uh 解增益、清持續回血10秒、HP×1000%範圍傷害；非攻擊力基準（cue 5–42）。
- 輔助體力+400%、每秒回血70%、技抗+60%，7秒；出動禁言敏捷型，作者指出對普攻流河童饅頭人可能不利。主要才能每2次攻擊技能觸發體力+500% 5秒（43–66）。
- 現行欄位確立HP基準，不足以證明戰鬥中暫時HP增益會提高該傷害；影片也明確保留疑問，需原生或實測證據。5/30實戰很快被擊殺，作者不推薦缺坦克者抽（67–95）。

## 來源及限制

完整 SRT cue 如上。名稱與有標示的數值核對 [RangerBook 2026/05/29 歷史快照](https://github.com/mti0224/rangerbook/blob/48c665aab7108589062c1bf737902a25b2e92220/res/Rangers_data.json)、[現行結構化資料](https://github.com/mti0224/rangerbook/blob/main/res/v2/rangers.json)；非影片當日的快照不保證當時完全相同。未核實數據、裝備簡稱和實戰推論不作確定事實。

## 2026-12-23 第四階段校對

12/17原生 HP/MUL 路徑讀攻方 UnitData 最大HP（與血紗同一 getter），乘10；不是當前剩餘HP。暫時增體是否改寫 UnitData getter 返回值尚未確認。

證據、位址與限制：[原生機制查核](../mechanics_verification.md#第四階段2026-12-23-再驗證1217-arm64)。
