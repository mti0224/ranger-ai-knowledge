# LINE Rangers 原生機制查核

查核日期：2026-12-14。這是靜態分析與原始資料校對，不是實機測試。原始字幕及影片歷史評價保持不變；資料版本不同時不得回推舊版。

## 可重現來源

- `arm64-v8a_20261203.zip` → `arm64-v8a/libgame.so`，SHA-256 `35d7a938d82640815a9ba326065d76023eb2cc6bc10d9878b0a204e819be857b`。
- `20261209.zip`（原始 JSON），SHA-256 `8032ccb0286342d55982958ef568456c54b48bb27204cf6d96d2786f6afb898c`。
- `20261130.zip`（歷史 JSON），SHA-256 `135aa32d76565df82f4ad6f9a9288a26e0a7b964e88a829f625f809e23d1eb95`。
- 以 `llvm-objdump -d --start-address=0x... --stop-address=0x... libgame.so` 重現以下 ELF 虛擬位址；符號已剝除，位址非所有版本通用。原始檔不隨本庫上傳。

## 普攻／技能命中及必中無效

原生一般分支支持 P=(1−min(D,0.99))×(1+H)+A（小數表示；D 為戰鬥閃避，H 為命中，A 為屬性命中補正）。普攻 0xCEE2EC–0xCEE400、技能 0xD03154–0xD032B4。核心普攻指令：

```asm
cee3bc fadd s0, s9, s0
cee3c0 fsub s2, s1, s10
cee3c4 fmul s1, s8, s1
cee3c8 fmadd s8, s2, s0, s1
cee3d4 bl arc4random@plt
cee3ec msub w8, w8, w9, w0
cee3f0 add w8, w8, #1
cee3f8 fcmp s8, s0
```

一般分支比較 1–100 整數亂數與浮點百分比門檻；例如 1.3% 門檻約為1%實際命中（不計浮點誤差與極小 modulo bias）。技能另有固定門檻與特殊模式分支，不把一般公式視為全部路徑。

`game_factor.json`：MAX_AVOID_FACTOR=0.99、MAX_SKILL_AVOID_FACTOR=0.99、MAX_SKILL_RESISTANCE_FACTOR=0.97、MAX_FIX_AVOID_PROB=0.5、MAX_FIX_SKILL_AVOID_PROB=0.5。後兩項僅為原始參數，不等同所有無效機率。

普通 0xCEE1C0–0xCEE248、技能 0xCF2C60–0xCF2D10 分支兩次呼叫 0x193E5B8 機率函式，支持必中／無效的四組結果：均未觸發或同時觸發→一般判定，僅必中→命中，僅無效→無效。特殊效果未窮盡。

## 防禦減傷

`DEFENCE_BASE_FACTOR=18000`；塔城另有 `TOWER_DEFENCE_BASE_FACTOR=1000`。0xC00CEC–0xC00D20 的 fadd、fdiv、fsub、fmul、fcvtzs 支持 A×(1−D/(k+D))=A×k/(k+D)，防禦率 D/(k+D)，此段結果轉整數。18000／72000／162000／342000 對應50／80／90／95%減傷。不是完整傷害公式，2016年係數及其他特殊貫穿路徑未核。

## 屬性基本對抗

兩份原始 `unit_elmt_cntrry.json` 皆支持下表。每格為傷害倍率／普攻及技能命中補正；列為攻方、欄為守方。

| 攻方 | 火 | 木 | 水 | 光 | 闇 | 無 |
|---|---|---|---|---|---|---|
| 火 |1/5%|3/30%|0.1/0%|1/5%|1/5%|1.5/20%|
| 木 |0.1/0%|1/5%|3/30%|1/5%|1/5%|1.5/20%|
| 水 |3/30%|0.1/0%|1/5%|1/5%|1/5%|1.5/20%|
| 光 |1/5%|1/5%|1/5%|1/5%|3/30%|1.5/20%|
| 闇 |1/5%|1/5%|1/5%|3/30%|1/5%|1.5/20%|
| 無 |0.5/5%|0.5/5%|0.5/5%|0.5/5%|0.5/5%|1/5%|

原影片無屬打有屬0%不符此兩版本。boss／特殊屬性不在表內。屬性強化及屬性命中的裝備乘法放大公式仍待完整原生驗證。

## 重置、子技能及範圍

`skill.json` 有23筆 SKILL_RESET（含測試與不同進化階段）。列出已核對資料的 `buffFactor / factor / range`，另有技能發動率 `probability`：

| 技能效果 ID | 數量 | 效果機率 | 範圍 |
|---|---:|---:|---:|
| hsk1371_fr_a |7|100%|360|
| hsk1418_moon_a |6|80%|350|
| sk1602_sh_b |6|80%|340|
| hsk1303_sally_a |6|60%|320|
| sk1555_af_a |5|80%|400|
| sk1452_ka_a |5|80%|380|
| hsk1511_ty_b |5|80%|350|
| hsk1645_jessica_b |5|80%|350|

第二階段確認上限為候選效果的判定名額，非成功數；目標遍歷順序及唯一性仍未知，不把影片示意演算法視為原始碼。

樞木朱雀 u1635e-su 的 attackRange=380；hsk1634_su 的 RSEARCH、rsearchRatio≈1.15、range=440，subSkills 依序 hsk1634_su_a（SPEED 0.6）、_b（SKILL_RESIST 0.6、7秒）、_c（DMG 47）。第二階段已追蹤子技能陣列解析、逐項效果分派及每項傷害計算；尚未完整確認降技抗狀態寫入是否在同次傷害讀取前生效。437是站位乘倍率的理論搜尋界限，不能等同每次實際技能中心；搜尋與碰撞邊界待查。

帕瓦 u1521h-po、u1522e-po 的 attackRange=400；hsk1521_po 及其子技能 range=460（原始技能範圍）；不是同一欄。sk1521_po_a CHANGE_SPLASH factor=250、subFactor=10，hsk1549_moon_b factor=250、subFactor=12、range=300，sk1619_ki factor=200。普轉範係數與輔助技能作用範圍不混用。

## 技抗、血紗、才能與控場

- 技抗上限原始參數0.97；0xCF81F0–0xCF8444 有相減、比較、非負限制與 1-R 的運算；第二階段已確認 UnitData 欄位映射及一般分支相減順序，見下節。
- 血紗：MAX_ABSORB_SHIELD_LIMIT=10，支持最大HP1000%護盾上限；MAX_ABSORB_SHIELD_PROB=2.0（完整口徑未核）。回血與溢出執行鏈未追完。
- 官方原始 `lang_unit.json` 的 `ab235_perforate_desc`（zh-Hant）確認普攻防護盾貫穿適用防護罩、體力增益（技能及才能）、完全保護罩、血紗；魔王、守護者、特殊敵人除外。這是官方文字證據，非原生流程。
- 魯路修：`ability.json` ab_tlt_1632 TLT_TIME_REPEAT、buffFactor=8；ab_tlt_1632_a activeProbability=0.9、buffFactorType=SKILL_IGNORE、subBuffFactor=5。每8秒90%機率持續5秒；可否攔截各類控場、解增益、降數值待核。
- 巨蟹座莎莉：hsk1630_sally_b DEBUFF／ATKSPD、factor≈0.1、subFactor=12；降攻速90%數值確認，普攻間隔是否十倍待核。
- 日比野卡夫卡：hsk1617_ka_a FEAR、subFactor=4、buffFactor=50；4秒確認，逃跑速度、碰撞、控場優先順序待核。
- 杉下京太郎：ab_tlt_1610 TLT_ATTACK_COUNT、buffFactor=3；ab_tlt_1610_a activeProbability=0.3、HEAL、buffFactor=0.5。攻擊間隔、獨立性及實際回復流程待核。

## 仍未確認

技能重置候選遍歷順序／唯一性、同次朱雀降技抗狀態寫入與讀取、屬性詞條完整公式、前後排與碰撞矩形、技能貫穿各修正來源分類及特殊分支、血紗回血流程、SKILL_IGNORE 的效果範圍、攻速與間隔、恐懼移動、Spec+各條件及歷史版本。未進行實機測試，未逐份驗證所有歷史裝備與影片。


## 第二階段：原生執行鏈（2026-12-14）

同一 libgame.so 與 JSON 檔案（SHA-256 見本文件首節），以 llvm-objdump 靜態查核。下列名稱為依資料解析器、虛擬表與使用位置推定的語意，不是已恢復原始符號。

### 技能冷卻重置：判定名額而非成功上限

- SKILL_RESET 解析為 enum 33（0xD39BA0、0xD39D88）。SkillData 的 factor 解析 0xD386B0–0xD386FC，getter 0xD3DB70（offset 0xA0、vtable +0x100）；buffFactor 解析 0xD38AA4–0xD38AF4，getter 0xD3E1B0（offset 0x2C8、vtable +0x430）；計數 getter 0xD3E1C0（offset 0x2CC）。
- 效果分派 0xCF31B0 呼叫 0xCF86E4：0xCF8770 檢查零上限（零值略過限制），0xCF8778 呼叫 0xD3D764 增加計數，0xCF8788 讀計數，0xCF878C 比較，0xCF8790 在 cap>=count 時通過。超出上限拒絕本次處理。0xCF28C8 可見子技能計數清零；完整生命週期仍未逐分支確認。
- 跳表 0xCF32A4（表位址0x748D7A，基準0xCF32B8）將 enum33 導至 0xCF34D8：讀 factor，0xCF34EC arc4random@plt，0xCF34F0 ucvtf s0,w0,#0x20，0xCF34F4 fcmp，0xCF34F8 b.pl 0xCF57D4（失敗、未退名額），成功 0xCF3500 bl 0xCCCF3C。
- 0xCCCF3C–0xCCCF8C 遍歷目標技能計時器集合（+0x560），呼叫 0xD3E624、0xD3E67C 並傳入0。不是僅隨機重置一項技能。
- 因此每次通過前置條件的效果處理先消耗名額再抽樣，並非一直抽到成功上限。若候選充足且各次近似獨立，N個名額、p機率下 E=Np、全成功 p^N；5／80%為4隻期望、32.768%全成功。6／80%為4.8、26.2144%；6／60%為3.6、4.6656%。候選順序、唯一性、其他前置拒絕條件及特殊分支仍待追蹤。

### 技能貫穿：直接扣除 UnitData 抗性，再合併其餘項

- skillPenetration 解析 0xD536A0–0xD536EC，UnitData setter 0xB16B90、getter 0xB16B88（offset0x730、vtable +0xA60）；skillResistance 解析 0xD536F4–0xD53740，setter 0xB16B80、getter 0xB16B78（offset0x72C、vtable +0xA50）。
- 0xCF8018 包裝函式，0xCF80A4 呼叫 0xCF81F0（x19防守方、x20攻擊方）。0xCF8274–0xCF82BC 讀攻擊方貫穿；守方 identity=3（GUARDIAN）及另一特定戰鬥物件的分支將貫穿設為0，後者確切身分待查。並非已確認所有魔王分類。
- 0xCF82C0–0xCF8304 讀防守方 UnitData 抗性，fcmp s0,s11，若抗性不大於貫穿則保留0，否則 fsub s12,s0,s11。0xCF8308–0xCF8318 才依序加其他項（守方+0x538、s8、s10、s9；包含效果類型10的查詢，個別來源未完全映射）。
- 0xCF8320–0xCF8324 非正值返回倍率1；特殊模式可另乘係數（0xCF83A0）。0xCF83EC–0xCF8408 讀技抗上限0.97並計算1−R；0xCF8564–0xCF8584 將倍率作用至傷害並轉整數。
- 一般分支 R=clamp(max(0,R0−P)+B,0,0.97)，傷害倍率1−R。R0為UnitData欄位（不必然裸面板），P為UnitData貫穿，B為後續合併的其他修正項。例R0=0.3、P=0.5、B=0.5，R=0.5；R0=0.5、P=0.2、B=0，R=0.3而非0.4。裝備、才能、BUFF各來源如何分類及特殊模式未完整驗證。

### 樞木朱雀：子技能順序與傷害重算（部分確認）

- 0xD38FA4–0xD3909C 依子技能字串分割順序建立陣列；0xCF2B3C 由 UnitData 子技能映射取得陣列並呼叫迴圈；0xCEA168–0xCEA318 遍歷陣列，0xCEA314 逐項呼叫效果分派 0xCF2F18（存在特定其他技能ID例外）。
- 0xCF3204–0xCF3210 每項效果分派呼叫 0xCF8444 傷害計算鏈；DMG enum1（0xCF3970）最終在 0xCF52B0–0xCF52C0 呼叫目標傷害虛擬函式。支持每子技能依序處理及傷害重算，而非單憑資料排列推測。
- hsk1634_su 的 _b 降技抗在 _c 傷害之前列出。若 DEBUFF 已同步寫入相應抗性狀態，後續傷害可讀到新狀態；目前未完成寫入／讀取的完整閉環，不能宣告同次傷害必定享受降抗。未進行實機動態測試。
