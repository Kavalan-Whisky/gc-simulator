# 垃圾回收模擬器 GC Simulator

互動式垃圾回收（Garbage Collection）教學模擬：真實物件圖可達性分析，而非腳本動畫。

## 功能
- **Mark-Sweep**：BFS 標記動畫、free list（first-fit 配置）、外部碎片率即時計算。
- **Copying collector**：From/To 半空間、存活物件複製壓實、forwarding pointer、空間互換。
- **Generational GC**：年輕代/老年代、Minor/Major GC、age 門檻晉升（promotion）、write barrier + card table（老→年輕引用作為 Minor GC 額外根）。
- 配置/移除 Root、建立/移除引用（含循環引用）、自動配置速率、Heap 大小調整。
- 統計：已用空間、存活/垃圾物件數、碎片率、GC 次數、回收量、模擬暫停時間、晉升數。
- Heap 格子視圖 + SVG 引用圖（垃圾以紅色虛線標示）。

## 原理
配置失敗時自動觸發 GC 再重試，仍失敗回報 OOM。存活判定完全由 Roots 出發的圖遍歷決定；循環垃圾因此可被回收（與引用計數法的關鍵差異）。

## Caveats（簡化）
以「格」為單位、暫停時間為依掃描量估算的模擬值、單執行緒 stop-the-world（無並發/增量/三色標記細節）、無弱引用/finalizer/物件頭。教育用途、非營利。

單一 `index.html`，無外部相依；`window.__app` 暴露 `createGC` 核心邏輯供測試。
