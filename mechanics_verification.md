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
- 血紗：【第三階段原生查核】`absorbShieldProp` 的讀入上限為2.0（200%回血係數，非發動機率），成功觸發以 UnitData 最大HP×係數轉整數，先補缺少HP，再將溢出量加至血紗護盾（上限10倍UnitData最大HP）。傷害類型1～3可進入此回血函式，呼叫端另有前置條件；所有類型與特殊傷害映射未核，不把UnitData最大HP直接等同所有戰鬥倍體後HP。
- 官方原始 `lang_unit.json` 的 `ab235_perforate_desc`（zh-Hant）確認普攻防護盾貫穿適用防護罩、體力增益（技能及才能）、完全保護罩、血紗；魔王、守護者、特殊敵人除外。這是官方文字證據，非原生流程。
- 魯路修：`ability.json` ab_tlt_1632 TLT_TIME_REPEAT、buffFactor=8；ab_tlt_1632_a activeProbability=0.9、buffFactorType=SKILL_IGNORE、subBuffFactor=5。每8秒90%機率持續5秒；【第三階段原生查核】SKILL_IGNORE 為 TESkillIgnore 類型30；一般敵方技能命中門檻先判定 cleanSkillAvoidProb（必中）和 fixedSkillAvoidProb（固定無效），只有必中成功時直接通過、只有固定無效成功時直接拒絕；兩者同時或皆未觸發才繼續至 SKILL_IGNORE 查詢，非零則拒絕。因此才能無效可能被單獨觸發的必中繞過，與固定無效不是同一機制。不同技能效果是否皆通過該門檻、特殊分支及才能觸發生命週期仍待核。
- 巨蟹座莎莉：hsk1630_sally_b DEBUFF／ATKSPD、factor≈0.1、subFactor=12；【第三階段原生查核】attackDelay/30為基礎秒數；ATKSPD的效果值f經1/f轉為間隔係數，各已生效同類效果的係數相乘。普通計時路徑為 T=max(Tmin,T0×max(0.1,1/(1/E+B)))，E為間隔乘積及另一加項之和、B為其餘兩組攻速修正和；零分母與特殊模式另有分支，Tmin為attack_ready及attack影格數之和/30。因此莎莉0.1係數在無其他修正且效果已生效時確實使基礎間隔乘10；實際出手仍受狀態、動畫下限及技能等影響。
- 日比野卡夫卡：hsk1617_ka_a FEAR、subFactor=4、buffFactor=50；4秒確認，逃跑速度、碰撞、控場優先順序待核。
- 杉下京太郎：ab_tlt_1610 TLT_ATTACK_COUNT、buffFactor=3；ab_tlt_1610_a activeProbability=0.3、HEAL、buffFactor=0.5。攻擊間隔、獨立性及實際回復流程待核。

## 仍未確認

技能重置候選遍歷順序／唯一性、朱雀降技抗特殊同步處理分支與實機複核（普通分支已定位延後套用）、屬性詞條完整公式、前後排與碰撞矩形、技能貫穿各修正來源分類及特殊分支、血紗傷害類型映射及戰鬥HP修正、SKILL_IGNORE 的效果範圍、攻速各加項來源與特殊模式、恐懼移動、Spec+各條件及歷史版本。未進行實機測試，未逐份驗證所有歷史裝備與影片。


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
- hsk1634_su 的 _b 降技抗在 _c 傷害之前列出。第二階段當時未完成寫入／讀取閉環；第三階段已發現普通 DEBUFF 經更新迴圈延後生效，修正先前同次可能受益的推論（見下節）。未進行實機動態測試。


## 第三階段：血紗、攻速、技能無效及朱雀降技抗（2026-12-14）

沿用首節原始檔與版本，重新核對 SHA-256。以下為 ARM64 靜態分析，未實機測試。各欄位與地址依該版本而定。

### 血紗（absorbShieldProp）

【第三階段原生查核】`absorbShieldProp` 的讀入上限為2.0（200%回血係數，非發動機率），成功觸發以 UnitData 最大HP×係數轉整數，先補缺少HP，再將溢出量加至血紗護盾（上限10倍UnitData最大HP）。傷害類型1～3可進入此回血函式，呼叫端另有前置條件；所有類型與特殊傷害映射未核，不把UnitData最大HP直接等同所有戰鬥倍體後HP。

- 0xD53AD0–0xD53B50 解析 absorbShieldProp、限制上限、呼叫 UnitData setter；getter 0xB16918（+0x6C8）。0xCEC8F4 處理回血：0xCEC938–0xCEC944 限定傷害類型1至3及有效條件，0xCEC950讀血紗係數、0xCEC96C讀 UnitData 最大HP，0xCEC984讀當前HP，0xCEC998算缺少量，0xCEC9A0–0xCEC9A4計算回血量及轉整數，0xCEC9A8比較溢出，0xCEC9C0先補血，0xCEC9CC呼叫護盾增加函式0xCEF964。原生格式字串 hp +%lld(absshd +%lld) 及 hp +%lld(absshd +0)。
- 0xCEF9F4–0xCEFA0C 計算容量，0xCEFA40附近檢查累積護盾上限。兩個 game_factor 原始參數 MAX_ABSORB_SHIELD_PROB=2.0、MAX_ABSORB_SHIELD_LIMIT=10。上限是屬性解析及護盾累積路徑，尚未證明所有其他暫時性加成也在解析上限內。完整傷害觸發呼叫鏈與各類型仍待查。

### 攻速（ATKSPD）

【第三階段原生查核】attackDelay/30為基礎秒數；ATKSPD的效果值f經1/f轉為間隔係數，各已生效同類效果的係數相乘。普通計時路徑為 T=max(Tmin,T0×max(0.1,1/(1/E+B)))，E為間隔乘積及另一加項之和、B為其餘兩組攻速修正和；零分母與特殊模式另有分支，Tmin為attack_ready及attack影格數之和/30。因此莎莉0.1係數在無其他修正且效果已生效時確實使基礎間隔乘10；實際出手仍受狀態、動畫下限及技能等影響。

- attackDelay 解析0xD4C09C–0xD4C0EC，UnitData getter 0xB158FC、offset0x154；0xCD05CC–0xCD05EC除30後寫UnitNode+0x2D8。0xCE1038及0xD020EC呼叫攻擊間隔函式0xCE3608。ATKSPD enum5（0xD3A1F0、0xD3A374）。
- 0xCFD8C0–0xCFD914 讀效果係數並計算1/f；0xCFEDF8 寫入攻速係數字典，0xCFF998–0xCFF9D4 從1開始相乘並寫入+0x32C。因此單一0.1效果轉為10倍基礎間隔係數；多個有效不同項可乘算，但同名效果覆蓋及上限條件另查。
- 0xCE3620–0xCE3644 在特定旗標時先將T0乘1.8。0xCE3680 E=+0x32C與虛擬+0x488(type5)之和；0xCE367C、0xCE3698取得B兩項；0xCE36BC–0xCE36E8 計算倒數與下限0.1（零分母回退常數99999）。0xCE3718–0xCE3738 特定分支另加兩個修正到倒數。0xCE3740–0xCE376C乘基礎間隔並限制動畫時間下限；0xD00A40–0xD00AD4讀取attack_ready與attack影格數、合計除30。此為普攻計時閾值，不等於所有實際出手時間。

### SKILL_IGNORE 與必中優先序

【第三階段原生查核】SKILL_IGNORE 為 TESkillIgnore 類型30；一般敵方技能命中門檻先判定 cleanSkillAvoidProb（必中）和 fixedSkillAvoidProb（固定無效），只有必中成功時直接通過、只有固定無效成功時直接拒絕；兩者同時或皆未觸發才繼續至 SKILL_IGNORE 查詢，非零則拒絕。因此才能無效可能被單獨觸發的必中繞過，與固定無效不是同一機制。不同技能效果是否皆通過該門檻、特殊分支及才能觸發生命週期仍待核。

- TESkillIgnore RTTI、vtable 0x1D33F68；類型設定0xD1D1E4、解析0xD25E68–0xD25E78。0xCF2B90 的兩個呼叫處0xCF2460及0xCF2A08在返回1時跳過後續效果處理。
- cleanSkillAvoidProb 解析0xD53A60–0xD53AB0（getter vtable+0x8E0）；fixedSkillAvoidProb 解析0xD53BF4–0xD53C90（getter+0x910）。0xCF2C60–0xCF2CCC分別抽樣；0xCF2CD8單獨必中返回0，0xCF2D10單獨固定無效跳到返回1；兩者相等時繼續。0xCF2D80–0xCF2D8C查目標能力容器的類型30，非零直接返回1。0xD20D84轉交查詢0xD1861C。此為共用門檻的相對順序，前置與後續特殊條件省略。

### 樞木朱雀：同一次降技抗的延後套用

【第三階段原生查核】普通 DEBUFF 的效果物件先寫入目標+0x320的清單，初始化已套用旗標+0x44=0；角色更新迴圈（0xCE10DC→0xCE26AC→0xCE2C4C）才呼叫0xCFD448，SKILL_RESIST類型10的DEBUFF在0xCFDBE4取負值、0xCFF918寫入+0x538抗性修正快取，並標記已套用。傷害讀取該快取而非直接讀取待處理清單。普通同次子技能順序執行路徑中，新增降抗尚未進入快取，因此支持同一次傷害不享有新降抗，而既有降抗仍可生效。未做實機驗證，特殊同步處理分支及其他修正來源未完全排除。

- 0xCF4714→0xCF7BF4；0xCF7D50、0xCF7D60取效果量與時間，0xCF7DE4建立效果物件，0xCF7E0C→0xCF7860。0xD2B670初始化旗標+0x44=0；0xD2B9DC/0xD2B9E4為讀寫旗標。0xCF78BC–0xCF78D4取DEBUFF字典（vtable+0x8D0→0xC957E4→UnitNode+0x320），0xCF7AB4／0xCF7B04只寫物件字典，沒有直接更新+0x538。
- 0xCE10DC→0xCE26AC為角色狀態更新呼叫；0xCE2B5C取得同一DEBUFF字典，0xCE2BD0讀旗標，未套用時0xCE2C4C呼叫0xCFD448。其跳表0x748DF4的type10分派0xCFDBA4，0xCFDBE4對DEBUFF係數取負（0.6→-0.6）；0xCFEBB0取技抗字典（vtable+0xC38→0xC96050→+0x4B8），0xCFF8B0寫入，0xCFF900–0xCFF918合計並寫+0x538；0xCFFB34–0xCFFB3C把已套用旗標設1。0xCF8308的技能傷害計算才讀+0x538。
- 這是一般新DEBUFF與狀態更新的路徑，並非每個子技能立即變更計算值。前一輪已生效的降抗可以參與傷害。仍須排除同次效果的其他額外同步路徑、特殊攻擊模式；暫不標為全部模式實機證實。


## 第四階段：2026-12-23 再驗證（12/17 ARM64）

原始資料：`20261209.zip` SHA-256 同首節；另以 `20261130.zip` 對照已存在的欄位。新版 `arm64-v8a_20261217.zip` → `arm64-v8a/libgame.so` SHA-256 `043500a791ce22872aa143490a06a1f49c88eafa37d5058dd9551b6c7f8a81c3`。下列位址均為新版 ELF VA，以 LLVM AArch64 disassembler 讀取（llvm-objdump 同可重現）；非實機測試。RangerBook 唯讀查核 commit [b77d9ff](https://github.com/mti0224/rangerbook/commit/b77d9fff722ac812f6f180384d0d46924e7354ac)，現行 rangers.json blob f4fe388b0efb44cb94c497cebade49d26d3cd7cd；原始欄位優先。不能將11/30及12/09資料當成一至七月的歷史快照。

### DMG_SKILL 才能：普通單擊與持續傷害共用增傷

- 原始 `ability.json`：ab_tlt_1344_a DMG_SKILL、ADD、7、持續-1、機率1；ab_tlt_1418_a 同類型、3、持續-1、機率1；兩者父能力皆 TLT_NO_CONDITION。sk1344_jr_a DMG/ATTACK/MUL 28；_b DOT/ATTACK/MUL 5、subFactor=5。sk1418_moon_b DOT/ATTACK/MUL 8、subFactor=6；_c BUBBLE factor≈0.9、subFactor=6、buffFactor=12，泡泡與DOT是不同效果。
- DMG_SKILL 字串解析 0xD25E80–0xD25E94 返回25；0xD1C978 設定能力類型25。共用傷害函式 0xCF84D0：0xCF8568 呼叫基礎倍率計算，0xCF858C 呼叫 0xD20C20；後者在 0xD20C80 查詢類型25，0xD20CB0–0xD20CEC 讀取與 ATTACK 基準相同的兩項 UnitData 攻擊欄位（vtable+320、+2480）、加總並乘才能係數，原生文字 `TLT:SKILL_DMG = %.0f`。0xCF85A8 將該增傷與原基礎傷害相加，之後處理抗性等。
- DMG enum1 與 DOT enum2 皆通過 0xCF3250–0xCF328C 的兩個 bitmask 條件，在 0xCF329C 呼叫共用函式 0xCF84D0、0xCF32A4 將結果存 x22。跳表0x748D9A（基準0xCF3344）分派 DMG→0xCF39FC，0xCF5348 傳 x22 至傷害呼叫；DOT→0xCF3A40，0xCF4D50 傳 x22 至0xCF6BF8，該函式保存並轉交傷害量建立持續傷害。支持普通兩種效果均得到加成，而非僅 DOT。
- 因此在相同攻擊基準、滿才能有效、忽略抗性、命中、屬性與其他修正，且DOT完整5跳的名目算例，深不可測的瘋狂 傑克 u1344h-jr 為 (2800+700)+(500+700)×5=9500%，原影片8800%少計單擊700個百分點。自行車選手饅頭人系列普通 DOT 名目800→1100%每跳（+37.5%），6跳6600%；並非泡泡本身傷害。未驗證實際跳數、戰鬥增攻是否同步計入所有基準、各特殊分支、實機結果及影片當日版本。

### HP 基準傷害：UnitData 最大HP

- 絕對的大哥 梅宮 一 u1604h-uh，sk1604_uh_b 為 DMG/HP/MUL factor=10，兩份 JSON 一致。新版解析 HP 字串 0xD38668–0xD38678 → 0xD388DC（enum2）；MUL 0xD3875C–0xD38774（enum3）。0xCF8568→0xCF6A70 讀取技能 factorType、applyType、factor；enum2 路徑 0xCF6B20–0xCF6B40 讀攻方 UnitData vtable+304（與血紗在0xCEC988–0xCEC994使用同一最大HP getter），0xCF6BF4→0xCF7F54，MUL 分支 0xCF8060–0xCF8064 相乘。因此普通原始傷害基準是 UnitData 最大HP×10，不是當前剩餘HP，亦非攻擊力×10。尚未追完暫時性增體效果是否改寫該 UnitData getter 的返回值；不能直接宣稱增體必定有效或無效。

### 礦物小偷／再生產

- 11/30、12/09 `game_factor.json` 均有 UNIT_PRODUCTION_SPEED_MIN_LIMIT=1.3。新版原生字串 0x720382，解析分支0xEAC608–0xEAC614→0xEAF31C，故該參數存在於新版程式（尚未完成執行時下限 clamp 的追蹤，不能標所有模式實測）。
- `ability.json` ab234_minthief：MIN_THIEF，INSTANT、activeProbability=0.5、buffFactor=500、subBuffFactor=1；官方繁中 `lang_unit.json` ab234_minthief_desc 明確說明限定PvP及公會戰，同陣營相同類型能力間隔1秒、奪取量受己方礦物上限與敵方剩餘礦量限制。這是原始資料及官方文字確認，非執行鏈閉環。若單角持續以1.3秒出動且每次均具判定資格、獨立抽樣，平均每2.6秒成功一次；同陣營其他角色共享冷卻及礦物條件會使此算例失效。

### 杉下京太郎：角色及普攻基礎間隔

- 12/09 unit.json 的 `u1610h-sk` 正式「狂暴的瘋狗 杉下京太郎」水力量、初始體力203200、站位120、attackDelay=105、abilityCode2=ab213_lastatk，持有 sk1610_sk/hsk1610_sk，與影片相符；`u1610u-sk` 體203600但無最後攻擊；`g126-guardian` 至 guardian4 是同名 GUARDIAN，站位380、attackDelay65、無 talentGroup，不是影片的P寵。原逐片筆記錯誤對應守護者已訂正。影片總攻2.7萬的口徑仍待核。
- 新版 0xCD05EC–0xCD060C 呼叫 UnitData vtable+368（attackDelay），浮點除30後寫入 UnitNode+728；0xCE3760–0xCE376C 另與動畫下限比較。105÷30=3.5秒是基礎普攻間隔。ab_tlt_1610 TLT_ATTACK_COUNT=3、子能力HEAL=0.5、機率0.3，故僅無其他中斷及獨立抽樣算例平均35秒；實際攻速、治療基準尚待核。

### 日比野卡夫卡恐怖效果

- 兩份原始 skill.json：hsk1617_ka_a FEAR factor=1、subFactor=4、buffFactor=50；usk1617_ka_a 對應7秒。官方繁中 hsk1617_ka_desc、usk1617_ka_desc 分別為4／7秒。
- 新版 FEAR 字串解析 0xD39CE4–0xD39CF4→0xD3A0F8 返回39；效果跳表分派至0xCF3E38。0xCF3E40–0xCF3E60讀 factor 並抽樣比較；成功 0xCF3E6C 呼叫0xCF0F3C 取得 subFactor 對應數值（FIXED），0xCF57C8→0xCDED10 對目標檢查多個條件與既有類型39狀態，0xCDEE6C→0xCDEED8 處理效果。支持 factor 是額外效果機率且 subFactor 是傳入時長，而非命中率；並非任何目標必定恐怖。buffFactor=50 未在這段呼叫中直接傳作速度，逃跑速度、碰撞及控場暫停仍待驗證。

### 後續優先項

緣城蒼吏同次禁言是否先於才能條件、朱雀特殊同步分支、技能重置候選順序/唯一性、屬強屬命裝備完整公式、血紗/HP暫時增益、恐怖移動及再生產 clamp、12月17日後新角色技能（本輪原始JSON截至12/09）、Spec+條件和歷史版數值。未對全部168部影片、38份簡報逐份完成原生查核。
