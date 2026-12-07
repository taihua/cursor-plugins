---
name: statechart
description: "用 TLC 檢查一個 TLA+ 模型，或檢查一份 Lean 4 證明，並把它畫成 Mermaid 圖。對 TLA+ 回報最短的 bug 路徑；對 Lean 4 回報白話英文的引理（lemma）圖、證明樹、缺口、失敗的步驟、原生程式碼（native code）和自訂公理（axiom）。用於 /statechart。"
disable-model-invocation: true
---

> 本文為 [`pstack/skills/statechart/SKILL.md`](../../../../pstack/skills/statechart/SKILL.md) 的繁體中文翻譯，僅供閱讀理解。agent 實際執行時讀的是英文原檔。

> 譯註：TLA+ 是一種用來描述系統行為並做「模型檢查」的規格語言；TLC 是它的模型檢查器；Lean 4 是一種定理證明器（theorem prover），可以用程式寫出並由機器檢查數學證明；Mermaid 是一種用文字畫圖的格式。

# Statechart（狀態圖）

用操作者（operator）的語言，畫出一個 TLA+ 系統如何在各個狀態之間移動，或一份 Lean 4 證明是怎麼運作的。

## 執行

`scripts/statechart` 會用 Node 22.18 到 22.x、Node 23.6 以上、Bun 1.1.5 以上或 Deno 2.0 以上來執行 `scripts/statechart.ts`。在原生 Windows 上，用 Node 22.18 到 22.x，或 Node 23.6 以上版本，執行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。第一個位置參數決定是 TLA+ 還是 Lean 4 模式。兩種模式下，`--out DIR` 都必須是新的或空的資料夾。

### TLA+ 模型

在 repo 之外的暫存資料夾中工作，寫一份 TLA+ 規格和它的設定檔，然後執行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

第一次執行 TLA+ 時會用 mise 安裝 TLC 和 Java，需要網路連線。`--tactics` 只適用於 `.lean` 檔，用在 `.tla` 輸入時會以 2 結束。

### Lean 4 證明

對釘選（pin）在 Lean `v4.34.1` 的 `.lean` 檔，或沒有 `lean-toolchain` 的獨立 `.lean` 檔執行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 接受完整的宣告名稱，或在 `FILE.lean` 中唯一的點號後綴。unsafe 宣告和不是定理的定義會以 2 結束。
- 把 `--out` 指向 repo 之外的暫存資料夾，讓圖不會留在你的工作目錄中。沒有 `--out` 時，輸出會放到 `FILE.lean` 旁邊的 `<short-theorem>-proof`。
- `--view FILE` 會把一個白話英文的 view 模組套用到 `lemmas.mmd` 和 `proof.mmd`。
- `--tactics` 會在 `proof.mmd` 的方框中顯示原始的 Lean tactic 行。
- `--config` 只適用於 TLA+ 規格，用在 `.lean` 輸入時會以 2 結束。
- 工具鏈的查找順序：先查 `LEAN_SYSROOT`，再從套件根目錄查 `PATH` 上的 `lean` 和 `lake`，最後是釘選在 `v4.34.1` 的 `mise` `http:lean` 安裝。每個找到的執行檔都必須回報 `v4.34.1`。任何其他的釘選或版本都會以 2 結束。
- 對 Lake 套件執行時，會就地呼叫 `lake setup-file`。`lake setup-file` 會寫入被 gitignore 的 `.lake/` 資料夾，如果套件沒有 `lake-manifest.json`，可能也會建立一個。先把 Lake 套件複製到暫存資料夾，讓 `.lake/` 不會留在你的工作目錄中。

## TLA+ 工作流程

### 撰寫規格

- 把操作者同意的每條規則寫成一個 `INVARIANT`（不變條件）。規則可以檢查某個畫面、某個結果、某個儲存的值或某則訊息。加上規則需要的任何變數，永遠不要為了讓規則成立而削弱它。
- 把 `Next` 寫成各個動作的析取（OR），例如 `YouPressPlay \/ YouPressStop`。否則 TLC 會把每一步都叫做 `Next`。
- 沒有任何後續步驟的狀態會違反 `NoDeadlock`（無死結），即使它是一個正確的結束狀態也一樣。如果某個 `INVARIANT` 或 `PROPERTY` 已經用了 `NoDeadlock` 這個名稱，這條規則就叫 `CHECK_DEADLOCK`。在 `Next` 中加一個什麼都不做的結束狀態動作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，並在 `step()` 中給它一個標籤。

### 選擇 TLA+ 圖的形式

把操作者語言的狀態標籤、箭頭標籤、階段、顏色和標題放進一個 `--view FILE` 模組。它匯出的 `state(vars)` 決定圖的形狀：

- 字串會畫出扁平的圖：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 陣列會畫出父狀態：`export const state = (v) => v.main.split(".");`
- 物件會為每個鍵畫出一個平行區域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

用操作者看得到或在意的東西標示狀態，例如「付款中」或「已持有租約，寫入待處理」，不要出現變數名稱。在 `vars` 中，TLA+ 序列是一個鍵從 1 開始的物件，所以 `v.pc[1]` 就是 `pc[1]`。集合是陣列。

匯出 `step(action, from, to)`，用 TLC 的動作名稱和該步驟前後的 `vars` 來標示箭頭。寫出操作者看到發生了什麼，例如「你按下播放」或「連線失敗」，不要寫出程式碼或 TLA+ 動作的名稱。當兩個動作在圖上產生相同的轉移時，給它們相同的標籤，讓它們共用一個箭頭。

當某一步需要某個條件時，用操作者的語言在方括號中附上條件，例如 `你按下播放 [在檔案載入期間]`。在區域圖中，不要為其他區域寫方括號。指令會自動加上其他區域的條件，例如 `[when Offline]`，而自訂的方括號會覆蓋它們。當一個沒有標籤顯示的值決定了目標狀態時，在標籤中說出結果，例如「讀取名冊失敗」。

view 還可以匯出三個可選的屬性：

- `group(vars)` 回傳一個階段名稱。當一個圖上狀態背後的模型狀態屬於不同群組時，那個狀態就沒有顏色。
- `colors` 把每個群組名稱對應到 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink`。
- `title` 設定圖的標題。

讓 `state()`、`group()` 和 `step()` 只依賴它們的參數。指令對每個模型狀態最多呼叫 `state()` 和 `group()` 各一次，對每一步最多呼叫 `step()` 一次，並在圖和 `report.md` 中重複使用這些答案。

圖會省略停留在同一個狀態標籤內的步驟。當操作者必須看到這樣的步驟時，就把標籤拆開。

目標是 20 個箭頭或更少。首先，把 `state()` 的標籤變得更粗略。合併行為相同的值，並省略操作者不需要的細節，例如一個回傳後什麼都不改變的進行中呼叫。保留每個 bug 路徑上的狀態和每個標記。永遠不要把 `breaks` 狀態變成 `mayBreak`，也不要合併違反不同規則的狀態。如果圖還是太擁擠，對不需要的步驟從 `step()` 回傳 `null`，例如每個狀態都有的重設，或重複的箭頭。隱藏步驟時，遵守四條規則：

- 讓每個圖上的狀態都能從某個起始狀態透過箭頭到達。
- 對每個在模型中能往下走的圖上狀態，至少保留一個出去的箭頭。
- 一個箭頭背後的所有步驟要嘛全部隱藏，要嘛全部不隱藏，這樣才不會讓它的條件變窄。
- 交接時列出被隱藏的步驟。

### 讀 TLA+ 報告

- 當一個狀態背後的每個模型狀態都違反某條規則時，它會得到 `breaks`；只有部分違反時，得到 `mayBreak`。圖例（Legend）會列出每個標記代表的被違反規則，並把多條規則合併到同一個標記上，所以交接時要說明哪個狀態違反了哪條規則。在區域圖中，當包含某個狀態的每個區域狀態組合都可能違反規則時，那個狀態就會得到標記。當某個組合可能違反規則、而它的狀態都沒有標記時，那個組合中的每個狀態都會得到標記。
- TLC 會越過違反規則的狀態繼續探索，所以圖會包含 bug 之後的狀態，而一個沒有上限的模型可能會永遠跑下去。讓常數保持很小，或加上一個 `CONSTRAINT`。
- 有 `VIEW` 或 `SYMMETRY` 時，TLC 會把等價的狀態合併成一個代表狀態。箭頭可能指向那個代表狀態，而不是該步驟實際到達的狀態，`report.md` 會在發生時註明。
- TLC 會在超出 `CONSTRAINT` 或 `ACTION_CONSTRAINT` 的狀態上檢查規則，但不會探索它們，也不會檢查它們是否死結。只有當最短的 bug 路徑結束在超出上限的狀態時，圖才會畫出那個狀態，`report.md` 會給出那條路徑。TLC 也會在 `ACTION_CONSTRAINT` 排除的步驟之後檢查規則，即使有另一條路徑到達了下一個狀態。只有當最短的 bug 路徑以被排除的步驟結束時，圖才會畫出那一步。
- 指令用一個 worker、以原樣的設定檔執行 TLC。當某條規則被違反時，它會拿掉那條規則並重跑 TLC，直到沒有規則被違反為止。第一次違反之後的重跑，會在 100,000 個不同狀態時停止。如果某次重跑達到那個上限或因錯誤而停止，`report.md` 會在「Rules not checked（未檢查的規則）」下列出被跳過的規則，圖也不會標記它們。這些規則可能成立也可能被違反。要檢查它們，就從設定檔中移除被違反的規則，或把模型縮小。因為設定上限的模組會改變 TLC 的變數順序，`PROPERTY` 的重跑可能會回傳不同的反例。
- `tlc.out` 存放 TLC 在原樣設定檔上的輸出。當圖省略了某條被違反規則的 bug 路徑時，`tlc-RULE.out` 存放找到它的那次執行的輸出。當 Java 以 `-XX:+UseParallelGC` 執行、而 TLC 重複它的第一個警告時，`tlc.out` 只記錄那個警告一次，因為 TLC 會從 `-tool` 輸出中省略重複的那份。

## Lean 4 工作流程

一次執行會對 `FILE.lean` 做一次 elaboration（展開與型別檢查），並把最多四個檔案寫進 `--out`：

- `lemmas.mmd` 畫出定理相依關係的 `flowchart TD`（流程圖），上限 60 個節點。每個引理會先顯示它的 docstring 摘要（在字詞或子句邊界截斷），下面才是它的短名稱，圖例會註明 `Arrows mean uses`（箭頭代表「使用」）。實線邊只會跨過編譯器產生的輔助宣告。虛線的 `via def` 邊會跨過使用者定義、opaque 或 inductive。粗線邊描出最短的未證明路徑。
- `proof.mmd` 在定理有 tactic 步驟時，畫出證明樹的 `flowchart TD`，上限 40 個區塊。方框會省略型別和綁定變數的前言，並從巢狀分支中去掉重複的父層前綴（例如 `mp.`）。它們會把標準的 Lean case 標籤 `mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true` 和 `false` 翻成白話英文。沒有 `--tactics` 時，方框會省略原始 tactic 腳本，並顯示主張（claim）、新的區域假設、用到的引理和結果：`Proven`（已證明）、`Unproven gap (sorry)`（未證明的缺口）、`Failing step`（失敗的步驟）、`Open goal`（未關閉的目標）或 `Depends on unproven gap`（依賴未證明的缺口）。
- `report.md` 列出稽核結論、最短的未證明路徑、完整的公理清單、每個區塊未截斷的假設、目標和 tactic 腳本、引理敘述，以及限定在目標定理範圍內的 Lean 診斷訊息。
- `facts.json` 存放由 `scripts/lean/Extract.lean` 寫出的 `format: 1` JSON。

### 撰寫 Lean 4 view

把白話英文的標題、主張摘要、群組名稱和分支描述放進一個 `--view FILE` 模組：

- `title` 是一個字串，或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)` 回傳一個白話英文字串、`{ label, group?, hide? }`、用來隱藏一個乾淨支援引理的 `null`，或 `undefined`。
- `group(info)` 回傳一個用來取代原始模組名稱的白話英文子圖標題、`null` 或 `undefined`。
- `branch(info)` 為證明樹的節點回傳一個白話英文字串，或 `{ label, detail? }`。`info` 帶有穩定的 `id` 值（例如 `"root"` 和 `"root.0"`），以及 `goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。當 `times > 1` 把目標不同的分支摺疊在一起時，`info.goal` 是 `""`，`info.newHyps` 是空的。
- `caseLabel(tag, info)` 為分割出來的分支回傳一個白話英文的邊標籤，或 `undefined`。

編譯器強制執行三條正確性（soundness）規則：

- view 永遠不能隱藏目標定理、任何含 `sorry` 或失敗步驟的節點、任何自訂公理、任何原生計算節點，或任何依賴未證明缺口或公理的引理。如果 view 試圖隱藏其中一個，指令會以 2 結束。
- view 永遠不能改變信任類別，也不能把一個未證明的分支變成綠色。狀態類別、紅色或琥珀色的形狀、粗線邊和信任標章永遠來自 Lean 的事實。
- 當 view 隱藏一個乾淨的支援引理時，編譯器會跨過它接上遞移的相依邊、保留所有公理（讓 `checkAxioms` 仍然和 `Lean.collectAxioms` 一致），並在圖例和 `report.md` 中記錄被隱藏的數量。

### 結束代碼與信任邊界

- 結束代碼 `0` 代表證明完整，最多只用到 `propext`、`Classical.choice` 和 `Quot.sound`。
- 結束代碼 `1` 代表稽核發現問題：`sorry`、目標定理中有失敗步驟、有未關閉的目標、未檢查的原生程式碼（例如 `native_decide` 或 `Lean.ofReduceBool`），或自訂公理。
- 結束代碼 `2` 代表參數無效、`--view` 匯出錯誤或違反正確性規則、不支援的 Lean 釘選版本、有 `module` 標頭的檔案、找不到或有歧義的定理，或 `checkAxioms` 或 `checkTree` 不變條件失敗。
- 結束代碼 `130` 或 `143` 代表 `SIGINT` 或 `SIGTERM` 中止了執行、終止了 worker 行程群組，且沒有寫出任何東西。

擷取 tactic 時會 elaborate 套件的程式碼，所以 Lean 圖是用來解釋證明的，不能取代獨立的建置或公理驗證關卡。

## 呈現圖

以 `mermaid` 程式碼區塊呈現：TLA+ 用 `chart.mmd`；Lean 4 先給 `lemmas.mmd`，再把 `proof.mmd` 當成可選的深入內容。

對 TLA+，圖的預算是 500 個狀態，以 TLC 在原樣設定檔上的計數為準。超過 500 個狀態時，指令只畫出 bug 路徑；當沒有規則被違反時，不會寫出 `chart.mmd`。它仍然會檢查每條規則，`report.md` 也會給出狀態數和每條 bug 路徑。要畫出完整的圖，就把模型縮小。

當操作者要求圖片，或圖太大、無法以文字閱讀時，依照 `references/render.md` 用 Pele 渲染圖。除非操作者要求，否則不要使用其他渲染器。

## 交接

把每張圖、它的 Mermaid 文字，以及把檔案重新產生到一個新 `--out` 資料夾的指令交給操作者。

- 對 TLA+，每個 bug 加一行：規則、操作者對那條規則的描述句，以及 `report.md` 中編號的路徑。說明模型省略了什麼，以及 `--view` 隱藏了哪些步驟。
- 對 Lean 4，先給白話英文的引理圖 `lemmas.mmd`，附上 `proof.mmd` 當作可選的深入內容。列出 `report.md` 中的每條未證明路徑和結束結論，並註明 `--view` 隱藏了哪些支援引理。

當 TLA+ 模型描述的是程式碼時，對照真實的程式碼重播每條 bug 路徑，可以是測試或實際重現，每個動作一步。如果某個 bug 沒有發生，在你證明模型沒錯之前，把它當成是模型錯了。
