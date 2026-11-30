# 041 — 2026-11-29 的倉庫整理：freeze 的 commit 對照與首頁位置

- 狀態：Proposed（2026-11-30）；使用者確認後 push 到 GitHub 的 main，即為 Accepted。
- 影響範圍：main 新增本文件與 `.github/README.md`；根目錄 `README.md` 還原成凍結時的版本。
  程式、測試、資料、結果、既有 decision 與 `docs/heldout/freeze.json` 都不變；tag `heldout-final` 不動。

## 背景

- 2026-11-29 公開整理倉庫時改寫了 Git 歷史，移除了僅供本機使用的工作檔與提交尾註，也從整段歷史移除了 `.github/README.md`
  （037 的作品集首頁）。所有 commit 的作者與時間都沒有改變，除了被移除的檔案之外，各 commit 的檔案內容也逐位元相同；
  但每個 commit 的 hash 都改變了。
- `docs/heldout/freeze.json` 記錄的 frozen_from_commit（`4b42a4a…`）與 frozen_tree（`c8bb86d…`）在新歷史中不存在。
  在新的 clone 上，`collect status --set heldout` 的 `freeze_problems` 只有一項「git failed while checking the freeze record」
  （`git rev-parse 4b42a4a…^{tree}` 失敗），無法驗證 freeze。decision 裡引用的 commit 編號（例如 031 的 freeze commit、
  037–039 的 tag `heldout-final` 指向的 commit）也都是舊編號。
- 2026-11-28 根目錄的 `README.md` 被改寫成新的首頁，違反 030 §2、§3（README 在 freeze 時封存，之後不改）與 037 第 1 點；
  從 frozen_from_commit 起算的差異因此多了 `M README.md`。
- freeze 之後只允許新增 decision 檔（023 §6、`collect/freeze.py` 的 `ALLOWED_AFTER_FREEZE`），所以對照寫在本文件，
  不另開文件。

## 決策

1. **對照**（新編號以 2026-11-30 GitHub 上的歷史為準；之後不再改寫歷史，這些編號不會再變）：

   | 項目 | 舊 | 新 |
   | --- | --- | --- |
   | frozen_from_commit（`freeze.json`） | `4b42a4a287a4cfea10bf4e0a32c9cbe000d34f59` | `9a55fbe90da9692a8888dd9b305c4dd796d3560a` |
   | frozen_tree（`freeze.json`） | `c8bb86dd8c0074c5b4c9625c6dff6589fcaa3b96` | `5dcb723db108ae9ce1d4e86cc5041871a058c1c3`（除了被移除的工作檔，其他內容逐位元相同） |
   | freeze commit（加入 `slots.json` 與 `freeze.json`；031） | `045bc27bab76cb78b12c439440a6a79f1c851335` | `cef37b06aa823feba286ee4b404c12e3b4fb58b8` |
   | tag `heldout-final` 指向的 commit（發布 100；031、037–039） | `e47f2c74ee22543eadcdfb566965c1e3f2d24a28` | `16b8370186b5ae208cc9db26fdd60eed36a7053c` |
   | `collect/canonical_policy.v1.json` 的 `code_commit`（011） | `131446d95190b6c1e84878e7105a60eb5fe1a2f9` | `126cf638f64504e2fe05260cd5a48957ca102be8` |

   decision 引用的舊 commit 共 34 個（含上表的 `4b42a4a`、`045bc27`、`e47f2c7`、`131446d`）：33 個有一對一的新 commit；
   `c9d114b` 只改了已從歷史移除的 `.github/README.md`，沒有新 commit。完整對照附在本文件末。
2. **首頁位置**：根目錄 `README.md` 還原成凍結時的版本（blob `91a1808`，與 frozen_from_commit、tag `heldout-final` 的
   README 逐位元相同）；2026-11-28 的首頁內容原封不動移到 `.github/README.md`（037 的例外）。GitHub 優先顯示
   `.github/README.md`，所以首頁看起來不變。
3. **`docs/heldout/freeze.json` 不修改**，舊編號留在紀錄裡；要對照時查本文件。
4. **freeze 檢查的程式不改。** 在新的 clone 上，`collect status --set heldout` 仍只會報 git 失敗（見背景），main 上
   `--set heldout` 的收集與方法執行照樣被拒絕（held-out 已完成，不會再跑）。037–039 的三項唯讀確認改成下面的「驗證方式」。

## 驗證方式

- `git diff --name-status 9a55fbe HEAD` 只列出：
  - 允許清單：`docs/heldout/slots.json`、`docs/heldout/freeze.json`、新增的 decision 檔；
  - 037 的 `.github/README.md`、038 的 `LICENSE`、039 的 `.github/workflows/ci.yml`、`ruff.toml`（都是 `A`）與
    `tools/with-remote-ollama`（`M`）。
- `git rev-parse HEAD:README.md` 與 `git rev-parse 9a55fbe:README.md` 相同（`91a18081475f9f1d6d7af75b111a076eb3a75dca`）。
- 把 freeze 紀錄的 frozen_from_commit、frozen_tree 換成上表的新編號（只在記憶體中，不改檔案）之後，
  `collect/freeze.py` 的 `freeze_problems` 只列出上面那五項（與 039 第 4 點相同）。
  2026-11-30 在 GitHub 的新 clone（本文件之前的 main）上，同樣的檢查列出 `.github/workflows/ci.yml`、`LICENSE`、`ruff.toml`、
  `tools/with-remote-ollama` 與 `README.md (M)`；本文件之後，`README.md (M)` 換成 `.github/README.md (A)`。
- 對照的產生方式：以 author 時間、committer 時間加標題，配對整理前的歷史（main、explore/032-argon 與 tag `heldout-final`，
  216 個 commit）與新歷史（同樣三個 ref，173 個 commit）：
  - 配對 172 組，沒有重複配對；每一組的作者與 committer 相同，tree 除了被移除的檔案之外逐位元相同，訊息除了提交尾註之外相同。
  - 整理前另有 44 個 commit 沒有配對：43 個只改了被移除的檔案，所以沒有新 commit；另一個是 2026-11-28 的 `03e1927`，
    整理時改了標題，時間、作者與 tree 都和新的 `3acc46b` 相同。新歷史中沒有配對的 commit 只有 `3acc46b`。

## 為什麼

- freeze 只允許新增 decision 檔；把對照寫在新的 decision 裡，不必改任何封存的檔案。
- `freeze.json` 是寫一次的紀錄（`collect/freeze.py` 要求 `slots.json` 與 `freeze.json` 只被同一個 commit 加入一次）；
  改它會讓紀錄不再是 held-out 執行時的那一份。
- 根目錄 README 在 freeze 時封存（030、037）；首頁放在 `.github/README.md` 就能顯示新的內容，不動封存的檔案。

## 放棄的替代方案

- **修改 `freeze.json`，換成新編號**：紀錄會被第二個 commit 碰到，也不再是 held-out 執行時的紀錄。
- **修改 freeze 檢查的程式，讓它認得新編號**：要改封存的程式與測試。
- **再改寫一次歷史**：新的編號由內容決定，移除檔案之後無法回到舊編號；而且已決定不再改寫歷史。
- **保留 2026-11-28 改寫後的根目錄 README**：違反 030 與 037。

## 對實驗的影響

- 沒有。程式、測試、資料、label、gold、結果與 Gate 判定都不變；凍結的 tree 除了被移除的工作檔之外逐位元相同。

## 附錄：decision 引用的舊 commit 編號

| 舊 | 新 | 標題 | 引用處 |
| --- | --- | --- | --- |
| `0319280` | `52f9c42` | Merge branch 'local-llm' (decision 029: local Ollama adapter and synthetic … | 028 |
| `045bc27` | `cef37b0` | Held-out freeze (decision 023 §4, §6): K 5, 50 slots; frozen from 4b42a4a … | 031 |
| `04afdf3` | `8b286fe` | Explore config: the user approved the total, ceiling USD 150 (032 §6 step 5) | 101 |
| `05018d6` | `37cc4b3` | Leakage audit v1 and Easy / Medium / Hard (decision 015) | 023 |
| `09cc96f` | `e05e507` | 021 Pilot revision (user decision 2026-10-11, option a): the overview says … | 023 |
| `0a474e8` | `e997508` | Support the Gemini API with the user's API key, dated prices and a free model … | 033 |
| `0fd72d7` | `b3d3a7e` | Clock audit fixes for methods: evidence times cover the millisecond shown … | 023 |
| `12d0c9a` | `4762ba6` | Docs after the Pilot gold: README evidence table with the gold precision / … | 023 |
| `131446d` | `126cf63` | Soak #5 passed R1-R9: the lock can collect (decision 008 results) … | 011；`collect/canonical_policy.v1.json` |
| `15f02f9` | `929ddce` | Clock audit fixes: one host-to-data conversion, window end with the second … | 023 |
| `1daa1ef` | `0513a79` | Evidence relevance: pooled citations, weak temporal / service labels and a … | 023 |
| `292e125` | `adc3a66` | 021 Pilot revision review: check every dump-all / retrieval prediction is … | 021 |
| `328a5a1` | `f5ab26d` | Gemini adapter: text after function responses starts the next user turn … | 035 |
| `36ff785` | `b8f2ad1` | 023/NEXT: user confirms the gold amount as 017 is written and the Pilot … | 028 |
| `3d59882` | `f58b795` | Agent tools v1: the seven decision-011 data-access tools over a cached sqlite … | 023 |
| `4b42a4a` | `9a55fbe` | Held-out plan (decision 023 §1, 026 #3-#6): 10 faults, no amendments (user … | 031、037、038、039、100；`docs/heldout/freeze.json` |
| `4fc290d` | `bbd733e` | Pre-freeze review fixes: A12 is a pending user decision and a freeze … | 023 |
| `54232fa` | `c09540f` | Docs sync (user decisions 2026-10-16): read-only `eval version-check` … | 023 |
| `5ab5363` | `7031743` | Renderer v2: a fixed top-level order so the 1024-byte cut never removes … | 017、019、020、021、023 |
| `677da55` | `56b67ad` | Explore config: Vertex AI global in the user's project (decision 034) | 101 |
| `77b6a25` | `9a4ed14` | 029: local Ollama adapter, truncation guard, model pinning and the synthetic … | 023 |
| `80de29e` | `7bc1c0e` | Merge branch 'main' into explore/032-argon | 101 |
| `8b67db4` | `16db129` | Agent harness v1: shared task text, tool-use loop, checked submit_diagnosis … | 023 |
| `a3d0a91` | `e198cd7` | Explore config: approved for the first Pilot incident, ceiling USD 15 … | 101 |
| `b18c8a0` | `d714bb4` | 029 review fixes: pin check before each held-out attempt, one config per run … | 023 |
| `c058a89` | `1448908` | 028: temporarily stop grafana from downloading its plugin at every start … | 028 |
| `c9d114b` | （沒有新 commit） | Front page: status line at the top (PORTFOLIO.md publishing rule; decision 037) | 038 |
| `d7576d2` | `6b31661` | 020 fix: a malformed evidence list is told which item is wrong and the … | 023 |
| `e47f2c7` | `16b8370` | Publish held-out final results (100) and decision 031: Gate NOT PASSED, Core … | 032、037、038、039、101 |
| `e74b6ba` | `3cd1b9d` | Failure taxonomy v1 (decision 022): one category per failure from the label … | 023 |
| `e829fba` | `192b60c` | tools: ignore SIGINT explicitly in the ssh subshell (039 point 6) | 039 |
| `efdc78e` | `aca2100` | Leakage templates mask the whole word that holds a digit (decision 015 … | 023 |
| `f001e94` | `66c342c` | 029 revision 1 review: with-remote-ollama uses only the server its own … | 021、029 |
| `fd09f41` | `72ea0ed` | Decode the collector log with replacement; decision 012 evidence for the … | 008 |

decision 以外：`tests/test_llm_baselines.py` 的一段 docstring 引用 `a268211`（新：`8042346`）。
