# 始源（暫定名）— 2.5D 冷兵器時代沙盒原型（主角素材整合包）

## 內容結構
- `index.html`：2.5D 沙盒主程式，已接駁 4 向企定（Idle）與 4 向 8 格跑步（Run）素材，並關閉多餘去背。
- `assets/player/idle_down.png`、`idle_up.png`、`idle_left.png`、`idle_right.png`：已去背透明 PNG。
- `assets/player/run_down.png`、`run_up.png`、`run_left.png`、`run_right.png`：已分格、去背並對齊腳底基準線嘅 8 格橫排 Sprite Sheet。

## 啟動方式
因瀏覽器對本機 `file://` 讀取圖片有安全限制，建議用本機伺服器或放上 GitHub Pages 開啟：
- `python -m http.server 8080` 然後開 `http://localhost:8080`
- 或直接將整個資料夾內容上傳至 GitHub Pages

## 操作說明
- **移動**：`WASD` / 方向鍵，或左下角虛擬方向掣
- **互動**：行埋農舍、鐵匠舖或古井按 `E` 或點擊提示掣
- **時間切換**：右上角切換「朝早 / 黃昏 / 夜晚」
