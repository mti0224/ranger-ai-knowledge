# Line Rangers 數據分析EP.121 || 命中率新認知－打破過往對命中的迷思 ||

- 影片 ID：`SyUlJnzxvwE`
- 發布 UTC：2026-07-13T12:56:46Z（匯出 manifest）
- 語言：zh-TW
- 來源：https://www.youtube.com/watch?v=SyUlJnzxvwE
- 原始字幕：[SRT](../raw_srt/2026-07-13_SyUlJnzxvwE_zh-TW.srt)
- SHA-256：`c10472eba33c99082e2518bb74f8c1e4106fb359e0ad64041c514947bf993c96`
- Git blob SHA：`14806bd4b17b4559ef4d5a01ecf280b377e1b592`
- 來源範圍：00:00:05,300～00:05:02,720（完整字幕；個別條目 cue 待細化）
- 狀態：初步分析；歷史評價不代表現行。

## 知識

- 【作者修正模型】過去以閃避減命中相抵的公式被2026/07影片否定。作者改為 P=(1−min(D,0.99))×(1+H)+A，D為含戰鬥增減益後閃避，H為進攻命中，A為屬性對抗補正；百分數以小數表示。最終上下限及取整方式未在字幕明示，不自行加上。
- 【算例】D=80%、H=20%／30%，不含A時由20%變24%／26%；D≥99%、H=30%時為1.3%，影片表述約1%不等於精確不變。作者因此認為高閃環境命中詞條效益低，仍需依實際閃避、必中、攻擊無效、屬性補正及裝備機會成本評估。
- 【證據】官方FAQ由作者轉述為降低對手閃避；公式非官方逐字證實，字幕無完整測試數據。舊有必中／無效判定流程作者認為不受修正影響，屬性補正另見2026-07-16 CKClmqsyaKQ。

## 校對來源與限制

現行名稱及角色數值核對：[official.json 固定 blob](https://api.github.com/repos/mti0224/rangerbook/git/blobs/f6ebfd650abf2c8873f09194a624d6526a5e7a09)（blob SHA，請以 GitHub blob API 查詢）；[現行角色資料](https://github.com/mti0224/rangerbook/blob/main/res/v2/rangers.json) blob `c858a3a410e11b903cb396191b004429a85623fc`。僅文中明確標示核對之欄位已查，其他數值、歷史版本與畫面尚未核實。

## 原始資料／反編譯校對

2026-12-14 原生靜態查核：普攻 `0xCEE3B0–0xCEE400`、技能 `0xD0324C–0xD032B4` 支持一般分支的公式；`MAX_AVOID_FACTOR`、`MAX_SKILL_AVOID_FACTOR` 均為 0.99。一般分支使用 `arc4random()%100+1` 與浮點百分比比較，因此 1.3% 門檻約為 1% 實際命中（非精確 1.3%）；特殊分支另計。

證據及限制：[原生機制查核](../mechanics_verification.md)。
