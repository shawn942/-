# 第 13 週習題：用 AI 和 minilib 學習 Lean 數學證明

資工 謝宗廷 111310543

參考：[lean-minilib](https://github.com/ccc-lean/lean-minilib/)、[minilib 書](https://ccc-lean.github.io/lean-minilib-books/book/html/Logic.html)、[Lean 安裝](https://lean-lang.org/install/manual/)

---

## 1. 我看懂了什麼：Lean 在做什麼？

Lean 是一個**程式語言**，同時也是一個**證明檢查器**。它的核心想法是 **Curry–Howard 對應**：

| 數學 | Lean（程式） |
|---|---|
| 命題 `P` | 一個型別 `P : Prop` |
| `P` 的一個證明 | 一個型別為 `P` 的值 `h : P` |
| `P → Q`（若 P 則 Q） | 一個函數：吃 P 的證明，吐 Q 的證明 |
| `P ∧ Q`（且） | 一對 `⟨hp, hq⟩` |
| `P ∨ Q`（或） | 左邊 `Or.inl hp` 或右邊 `Or.inr hq` |
| `¬P`（非） | `P → False` |
| `∀ x, P x` | 對每個 x 都能給出證明的函數 |
| `∃ x, P x` | 一對 `⟨某個 x, P x 的證明⟩` |

所以「**證明一個定理**」在 Lean 裡就等於「**寫出一個型別正確的程式**」。

### 範例 1：且的交換律（直接寫證明項）

```lean
theorem and_swap (p q : Prop) : p ∧ q → q ∧ p :=
  fun ⟨hp, hq⟩ => ⟨hq, hp⟩
```

我的理解：這是一個函數，拿到 `p ∧ q` 的證明（拆成 `hp`、`hq`），把它們對調組回去，就是 `q ∧ p` 的證明。

### 範例 2：同一件事，用 tactic 寫

```lean
theorem and_swap' (p q : Prop) : p ∧ q → q ∧ p := by
  intro h            -- 假設 h : p ∧ q，目標變成 q ∧ p
  obtain ⟨hp, hq⟩ := h   -- 拆開 h
  exact ⟨hq, hp⟩     -- 直接給出答案，目標關閉
```

`by` 後面是 **tactic 模式**：Lean 會顯示「目前目標 (goal)」和「手上的假設」，每一行 tactic 把目標改寫或拆小，直到**沒有剩下的目標**（VS Code 右邊顯示 `No goals`）。

常用 tactic：

| tactic | 作用 |
|---|---|
| `intro h` | 目標是 `P → Q` 時，假設 P，改證 Q |
| `exact e` | 直接給出證明項 |
| `apply f` | 用定理 f 倒推，目標變成 f 的前提 |
| `constructor` | 把 `P ∧ Q` 拆成兩個目標 |
| `cases h` / `obtain` | 拆開假設（且、或、存在） |
| `left` / `right` | 選擇要證 `∨` 的哪一邊 |
| `induction n` | 數學歸納法 |
| `rw [h]` | 用等式 h 改寫目標 |
| `simp` | 自動化簡 |

### 範例 3：數學歸納法

```lean
theorem zero_add' (n : Nat) : 0 + n = n := by
  induction n with
  | zero => rfl                       -- 基底：0 + 0 = 0
  | succ k ih => rw [← Nat.add_assoc, ih] -- 歸納步：0+(k+1) 改寫成 (0+k)+1，再用歸納假設 ih : 0 + k = k
```

這跟紙上寫的歸納法一模一樣：先證 n = 0，再假設 n = k 成立證 n = k+1。

### 範例 4：排中律與反證法

minilib 的 `Minilib.Logic` 加入了**排中律** `P ∨ ¬P` 作為公理（直覺主義邏輯本身沒有這條）。有了它就能做反證法、雙重否定消去：

```lean
theorem not_not_elim (p : Prop) : ¬¬p → p := by
  intro hnn
  cases Classical.em p with
  | inl hp  => exact hp                  -- p 成立，直接得證
  | inr hnp => exact absurd hnp hnn      -- ¬p 與 ¬¬p 矛盾
```

### minilib 是什麼

minilib 是老師做的「小型 mathlib」，只用 Lean 核心、不依賴 Mathlib，約 5,500 行。從 `Logic`（命題與量詞邏輯）出發，往上蓋出集合與函數（De Morgan、Cantor 定理）、數論（質數無限多、費馬小定理）、代數（群、環、二項式定理）、實數與分析（中間值定理、均值定理）、機率（Bayes 定理）。
我的理解是：**每個大定理都是由前面小定理一步步組起來的**，就像寫程式時呼叫函式庫一樣。

---

## 2. 為什麼這樣就算「證明完畢」？

這是本題重點。我整理出四個理由：

### (1) 證明 = 通過型別檢查

當我寫 `theorem T : P := 證明`，Lean 的**核心 (kernel)** 會檢查「證明」的型別是不是真的等於 `P`。
型別對了 → 這就是 P 的一個合法證明。型別不對 → 編譯錯誤，紅線。
沒有「差不多」、沒有「顯然可得」：每一步推理都必須是規則允許的。

### (2) Tactic 也只是幫忙「產生證明項」

`by ...` 裡的 tactic 再聰明（`simp`、`omega`、AI 產生的也一樣），最後都會產出一個證明項，**還是要交給 kernel 重新檢查**。
所以就算 tactic 或 AI 有 bug，也不會讓錯的證明過關。需要信任的只有那個很小的 kernel，這叫 **de Bruijn 原則**。
這也是為什麼「用 AI 寫 Lean」是安全的：AI 可以亂猜，但猜錯 Lean 就不會接受。

### (3) 沒有 `sorry`

`sorry` 是「先跳過，之後再證」的佔位符。有 `sorry` 的檔案仍能編譯，但會出現警告 `declaration uses 'sorry'`。
**證明完畢 = 沒有剩下的目標，也沒有任何 sorry。**

### (4) 用 `#print axioms` 確認只依賴可接受的公理

```lean
#print axioms not_not_elim
-- 'not_not_elim' depends on axioms: [Classical.choice, propext, Quot.sound]
```

這行會列出定理最終依賴了哪些公理。如果看到 `sorryAx`，代表證明裡偷藏了 sorry，**不算證完**。
minilib 的 `scripts/AxiomAudit.lean` 就是把整個函式庫所有定理都做這個檢查，確保只用到允許的公理（Lean 的標準公理加上 minilib 自己的排中律）。

### 總結

> 證明完畢 = `lake build` 成功、沒有錯誤、沒有 `sorry`、`#print axioms` 只列出被接受的公理。
>
> 到這一步，定理的正確性只取決於「Lean kernel 正確」和「那幾條公理為真」，不再依賴人的眼睛或 AI 的判斷。

這跟紙筆證明最大的不同：紙筆證明靠老師或審稿人「讀懂並相信」，Lean 證明靠電腦「逐步機械驗證」。

---

## 3. 我怎麼跑起來

```bash
# 安裝 Lean（elan）後
git clone https://github.com/ccc-lean/lean-minilib.git
cd lean-minilib
lake build                              # 編譯整個函式庫與 Examples.lean
lake env lean scripts/AxiomAudit.lean   # 稽核所有定理用到的公理
```

用 VS Code 裝 Lean 4 擴充套件打開 `.lean` 檔，游標移到 tactic 上，右邊 Infoview 會顯示當下的目標，是學習時最有幫助的工具。
也可以在 [live.lean-lang.org](https://live.lean-lang.org) 直接貼上本文的範例試跑。

---

## 4. 心得

- Lean 把「證明」變成「寫程式」，`→` 是函數、`∧` 是 pair，這個對應讓我覺得證明沒那麼抽象。
- Tactic 模式很像在跟電腦對話：它告訴我還剩什麼要證，我一步步把目標拆小。
- AI 很適合用來猜下一步 tactic，但真正讓我相信定理成立的不是 AI，而是 Lean kernel 的檢查。
