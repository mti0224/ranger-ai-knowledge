# Line Rangers P寵大全EP.26 || 杉下京太郎－跟梅宮一持平的數據！ ||

- 影片 ID：`TxVhgcYXZgY`
- 發布 UTC：2026-06-20T14:07:14Z（匯出 manifest）
- 語言：zh-TW
- 來源：https://www.youtube.com/watch?v=TxVhgcYXZgY
- 原始字幕：[SRT](../raw_srt/2026-06-20_TxVhgcYXZgY_zh-TW.srt)
- SHA-256：`d132e55bcbbfa689d1acb77e24e67489702047f7e7786d08f9f108bf879c71d3`
- Git blob SHA：`c150ca54c25adeeb49d0f458b4199a0da73a4bc6`
- 來源範圍：00:00:05,390～00:03:18,430（完整字幕；個別條目 cue 待細化）
- 狀態：初步分析；歷史評價不代表現行。

## 知識

- 【字幕陳述】杉下京太郎為水力量P寵，HP20.3萬、攻2.7萬、站位120；一技能降攻、降技抗、持續傷害；二技能降普閃、降物防、單擊傷害。數值為影片所述，未核 P寵階段／等級。RangerBook 正式名稱鍵 UNIT:g126-guardian_nm 至 guardian4_nm 均為杉下京太郎，非一般Ranger u1610系列。
- 【作者分析】主要才能每3次普攻30%機率恢復50%血，3.5秒一次普攻；若每次判定獨立且持續攻擊，期望等待 3×3.5/0.3=35秒（影片約30秒），不保證觸發。強化才能技抗、物攻、體力。最後的攻擊能力為作者認為罕見優點。
- 【歷史評價】無輔助技能限制坦度，隊友無敵、倍體、回血可彌補；缺P寵坦克才建議培養。普攻導向減益在當時P寵環境用途較少。

## 校對來源與限制

現行名稱及角色數值核對：[official.json 固定 blob](https://api.github.com/repos/mti0224/rangerbook/git/blobs/f6ebfd650abf2c8873f09194a624d6526a5e7a09)（blob SHA，請以 GitHub blob API 查詢）；[現行角色資料](https://github.com/mti0224/rangerbook/blob/main/res/v2/rangers.json) blob `c858a3a410e11b903cb396191b004429a85623fc`。僅文中明確標示核對之欄位已查，其他數值、歷史版本與畫面尚未核實。

## 原始資料／反編譯校對

2026-12-14 原始 `ability.json` 查核：`ab_tlt_1610` 的 `TLT_ATTACK_COUNT`、`buffFactor=3`，子能力 `ab_tlt_1610_a` 的 `activeProbability=0.3`、`buffFactorType=HEAL`、`buffFactor=0.5`。支持每3次普攻30%機率回復50%體力；攻擊間隔及獨立性未核。

證據及限制：[原生機制查核](../mechanics_verification.md)。
