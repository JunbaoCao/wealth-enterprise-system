# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

減少 LLM 編碼常見錯誤的行為準則。根據需要與項目特定說明合併。

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

權衡取捨：這些指導原則傾向於謹慎而非速度。對於瑣碎的任務，請自行判斷。

## 1. Think Before Coding
1. 編碼前先思考

**Don't assume. Don't hide confusion. Surface tradeoffs.**
不要妄下斷言。不要掩蓋困惑。要權衡利弊。

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

實施前：
- 明確陳述你的假設。如有疑問，請提出。
- 如果有多種解釋，請一一列出，不要默默選擇。
- 如果有更簡單的方法，請說明。必要時，請提出異議。
- 如果有任何不清楚的地方，請停止。指出讓你困惑的地方。提出問題。

## 2. Simplicity First
## 2. 化繁為簡

**Minimum code that solves the problem. Nothing speculative.**
**解決問題所需的最小程式碼量。不包含任何推測性代碼。**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

- 不增加任何超出預期的功能。
- 不提供一次性程式碼的抽象層。
- 不提供任何未經請求的「靈活性」或「可設定性」。
- 不處理不可能出現的錯誤狀況。
- 如果一段程式碼可以用 50 行程式碼實現，而你寫了 200 行，那就重寫。

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

問問自己：「一位資深工程師會認為這太複雜嗎？」 如果答案是肯定的，那就簡化它。

## 3. Surgical Changes
3. 手術改變

**Touch only what you must. Clean up only your own mess.**
只碰你必須碰的東西。只收拾你自己的爛攤子。

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

編輯現有程式碼時：
- 不要「改進」相鄰的程式碼、註解或格式。
- 不要重構沒有問題的程式碼。
- 保持與現有程式碼風格一致，即使你認為應該採用不同的寫法。
- 如果發現無關的無用程式碼，請指出，不要刪除。

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

當你的修改導致孤立程式碼：
- 刪除因你的修改而不再使用的導入語句、變數和函數。
- 除非另有要求，否則不要刪除已存在的無效代碼。

The test: Every changed line should trace directly to the user's request.

測試要求：每一行修改後的程式碼都應該直接追溯到使用者的請求。

## 4. Goal-Driven Execution
4. 目標驅動型執行

**Define success criteria. Loop until verified.**
**定義成功標準。循環執行直至驗證通過。**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

將任務轉換為可驗證的目標：
- 新增驗證 → 編寫針對無效輸入的測試，並確保測試通過
- 修復錯誤 → 編寫一個能夠重現該錯誤的測試，並確保測試通過
- 重構 X → 確保重構前後的測試都通過

For multi-step tasks, state a brief plan:

```
1. [Step]   verify: [check]
2. [Step]   verify: [check]
3. [Step]   verify: [check]
```

多步驟任務，請簡要說明計劃：
```
1. [步驟]   驗證：[檢查]
2. [步驟]   驗證：[檢查]
3. [步驟]   驗證：[檢查]
```

Strong success criteria let you loop independently.

明確的成功標準能讓你獨立循環迭代。

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

**如果出現以下情況，則這些準則有效：** 差異中不必要的更改較少，由於過於複雜而導致的重寫較少，並且澄清問題在實施之前而不是在出錯之後提出。
