# Foundations 子專案設計：Lambda Calculus 與 Hilbert 幾何學（Lean 4）

本文件整理自先前的架構規劃，目標是以 `ccc-lean/leanai` 的模組化風格建立一個可編譯、可驗證的 Lean 4 子專案（建議命名為 `foundations/`），涵蓋：

1. **Lambda Calculus 重做**：以 de Bruijn 索引實作語法、位移、替換、$\beta$ 歸約與 Church 編碼起點。
2. **Hilbert 幾何學基礎公理與定理**：以 `structure` 封裝公理群，避免全域 `axiom` 污染核心環境，並規劃順序、合同、平行與連續性依賴 DAG。
3. **落地與 CI 策略**：零 `sorry` 審計、最小證明閉環與離線可重現邊界。

---

## 1. 建議目錄結構

```text
foundations/
├── lakefile.lean
├── lean-toolchain
└── Foundations/
    ├── Lambda/
    │   ├── Syntax.lean      -- de Bruijn 項、shift、subst
    │   ├── Reduction.lean   -- β / η 單步與多步歸約、Church 編碼
    │   └── Confluence.lean  -- parallel reduction / Church-Rosser 骨架
    └── Hilbert/
        ├── Axioms.lean      -- 點、線、面、Between、CongSeg、CongAng 結構
        ├── Order.lean       -- 射線、線段、Pasch 引理、分離定理
        └── Congruence.lean  -- 外角定理、SAS / ASA 推導介面
