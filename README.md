# 分支策略演示

以動畫逐步對比兩種分支策略：

1. **現行策略**：release 從 master 拉，下迭代需求從 master 拉並提前合入 master
2. **級聯 release（修正版）**：release/N+1 從 release/N 拉，CI 單向級聯合併，master 嚴格等於生產
3. **插隊需求**：從 master 拉，搭 release-patch 上線，合回 master 後自動級聯到所有 release 線

## 使用

純靜態頁面，直接用瀏覽器打開 `index.html`，或：

```bash
python3 -m http.server 8765
```

← → 方向鍵切換步驟，空白鍵自動播放。
