# Taiwan Night Market FPS（臺灣夜市第一人稱射擊）

[English](README.md) | 繁體中文

**臺灣夜市第一人稱射擊** — 一款 DOOM 風格、以臺灣夜市為背景的
第一人稱射擊遊戲。

目前版本：**v0.1.0**（2026-12-14）

用主角視角在夜市巷子裡走，食物敵人從攤位衝出來攻擊你，
每個區域最後有一位食物 BOSS：大雞排王、大香腸王、大牛排王。

使用 [pixelcore](https://github.com/xikhar/pixelcore) skill 建立。
姊妹作：[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)
（橫向捲軸版）。

直接在瀏覽器玩：https://renfu-her.github.io/taiwan-night-market-fps/

## DEMO 畫面

主選單，從 GitHub Pages 版用瀏覽器截圖。

![DEMO：主選單](screenshots/demo-menu.jpg)

第一區雞排街的第一人稱遊玩畫面，手拿糖葫蘆串、Auto 自動射擊開啟，
小地圖和 HUD 都看得到。

![DEMO：第一人稱遊玩畫面](screenshots/demo-gameplay.jpg)

## 目前實際狀況

v0.1.0 可以玩：

- 主選單：標題、開始遊戲、操作說明、武器 Auto 開關設定
- 第一人稱 raycasting（Wolfenstein/DOOM 風格偽 3D），800×450（16:9），
  手機等比例縮小
- 夜市巷子迷宮：攤位招牌牆面（珍珠奶茶、香雞排、糖葫蘆、滷肉飯、
  蚵仔煎、夜市牛排）、燈籠、霓虹招牌、夜空
- 敵人和 BOSS 是 billboard sprite，會被牆正確遮住
- 三種敵人，會尋路追玩家並攻擊
- 三個區域，每區最後打 BOSS
- 三種可以選擇的夜市武器，Auto 自動攻擊預設開啟
- 補血飲品、暫停選單、合成音樂和音效
- 破關結尾：「Congratulations!」、「Winner」、捲動製作人員列表
- 手機觸控：虛擬搖桿、滑動轉向、射擊按鈕

遊戲本體是單一檔案 `index.html`（從 Muse 裡開發遊戲的網頁 artifact
匯出）。遊玩方式：用瀏覽器打開 `index.html`，或是用任何靜態檔案
伺服器開啟這個資料夾：

```sh
python3 -m http.server 8000
# 然後打開 http://localhost:8000/
```

不需要 build，也不需要安裝任何套件。

## 敵人與 BOSS

| 敵人 | 行為 |
| --- | --- |
| 小雞排 | 衝過來近戰咬人 |
| 辣椒怪 | 保持距離，丟辣椒彈 |
| 臭豆腐 | 走得慢，但是血很厚 |

敵人會用 BFS 尋路穿過巷子追玩家。被打到扣血；撿珍珠奶茶、
冬瓜茶可以補血。

| 區域 | BOSS | 長相 |
| --- | --- | --- |
| 第一區 | 大雞排王 | 寬扁金黃炸雞排，戴王冠 |
| 第二區 | 大香腸王 | 細長彎曲紅棕香腸，戴廚師帽、手拿蒜頭 |
| 第三區 | 大牛排王 | 厚重深紅牛排，油花紋路，手拿叉子和牛排刀 |

三位 BOSS 長得完全不一樣。BOSS 血條在畫面上方中央，攻擊方式有
衝刺、散射、召喚小怪，血少時會狂暴加速。

## 操作方式

| 動作 | 按鍵 |
| --- | --- |
| 移動 | W / A / S / D |
| 轉向 | 按住滑鼠左鍵向左轉、右鍵向右轉，或 ← / → |
| 射擊 | F（手動模式）；Auto 自動射擊預設開啟 |
| 切換武器 | 1 / 2 / 3 或 Q |
| 暫停 | 空白鍵或 Esc |

手機：虛擬搖桿移動、滑動轉向、畫面射擊按鈕。

武器是夜市常見的東西，拿在畫面下方中央：糖葫蘆串、套圈圈、
珍珠奶茶炮。HUD 顯示彈藥和剩餘次數，巷子裡撿補給補充。

### Auto 自動攻擊

武器**預設就是 Auto**：敵人或 BOSS 進入準心附近和武器射程時，
會自動射擊。可以在設定裡關閉（主選單或暫停選單），改成手動射擊。
Auto 不會幫你移動或轉向。HUD 會一直顯示目前是 Auto 還是手動。

### 防 3D 暈舒適模式

有使用者玩第一人稱會 3D 暈，所以**舒適模式預設開啟**：視野縮窄到
約 62° 減少魚眼變形，轉向較慢且平滑，移動加減速平滑，關閉走路晃動，
震屏縮到約一成，射擊後座大幅減弱，畫面邊緣有靜止暗角邊框、中央準心
有固定參考圈，眼睛有穩定參考點。幀率用固定時間步進並限制卡頓時的
幀間隔，避免鏡頭跳動。主選單和暫停選單都有防暈舒適設定：舒適模式
開關、視野 FOV 窄／中／寬、轉向靈敏度慢／中／快（預設皆為中）。
設定換區和重新啟動都會保留。如果還是暈，坐遠一點、畫面不要開太大、
玩一陣子休息一下。

## 破關結尾

打贏第三區大牛排王後，播放結尾序列：

1. **Congratulations!** 從畫面中間彈出
2. **Winner** 在中間登場
3. 捲動製作人員列表，寫有哪些人、負責什麼：

   - Game Design / Director — Ren
   - Programming / Pixel Art / Music — 阿晶 (Muse)
   - Level Design — Ren & 阿晶
   - Boss Design — 三位 BOSS 王
   - Engine / Skill — pixelcore
   - Special Thanks — 臺灣夜市的小吃攤販們
   - Thanks for Playing!

## 更新紀錄

- **2026-12-14 — 滑鼠按鍵轉向**：轉向從點畫面鎖定滑鼠移動，改為
  **按住滑鼠左鍵向左轉、按住滑鼠右鍵向右轉**（放開停止，右鍵不會
  跳出瀏覽器選單）。方向鍵和手機滑動轉向保留。左鍵改轉向後，手動
  射擊改為只按 **F**；Auto 自動射擊維持預設開啟。
- **2026-12-14 — 防 3D 暈舒適模式**：有使用者回報會 3D 暈後加入。
  舒適模式預設開啟（視野縮窄、轉向平滑變慢、關閉走路晃動、震屏和
  後座減弱、靜止暗角和準心參考圈），主選單和暫停選單可以調視野
  FOV 和轉向靈敏度。詳見上方「防 3D 暈舒適模式」。
- **2026-12-14 — v0.1.0**：第一版。DOOM 風格第一人稱夜市、三種敵人、
  三區 BOSS、三種夜市武器（Auto 預設開啟）、補血飲品、暫停選單、
  Congratulations / Winner / 製作人員列表結尾。

## 如何建立

使用 [pixelcore](https://github.com/xikhar/pixelcore) agent skill 建立，
接在橫向捲軸版
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)
（v0.2.1）之後。製作人要求做 DOOM 風格版本：第一人稱、在夜市裡走、
有其他敵人攻擊、要有 BOSS 戰。

老實記錄實作方式：

- 渲染用 Canvas 2D raycasting（偽 3D），因為在這個環境最可靠：
  橫向捲軸版早期用 WebGL 打包曾經在預覽畫面一片黑，而且這裡
  headless Chrome 無法啟動（瀏覽器啟動政策限制），pixelcore 的
  Chrome 截圖／錄影腳本在這個環境還是跑不起來。畫面驗證改用在
  瀏覽器打開遊戲，以及 build 時瀏覽器 probe 的截圖。
- 敵人用 BFS 在巷子格子上尋路，會繞過轉角追玩家，不會卡在牆邊。
- Sprite 用 billboard 繪製，有牆面遮蔽，大小隨距離縮放。
- 音樂和音效用 Web Audio 合成，沒有音檔。
- 驗證方式：桌機和手機截圖（主選單、第一人稱遊玩畫面、武器、HUD、
  敵人、小地圖）、實際操作 probe（開始、換武器、暫停／繼續、手機
  射擊鈕、敵人走進準心被 Auto 自動射殺），以及 17 項自動化程式測試
  （Auto 開火命中、Auto 關閉不自動開火、手動射擊、受傷扣血、補血、
  換武器、BOSS 出現／打贏進下一區、最終 BOSS 破關、移動、轉向）。
- 還沒親手驗證的：滑鼠鎖定轉向的手感、手機搖桿拖曳手感、音效實際
  聽感。BOSS 特寫截圖也還沒拍到；BOSS 出現和破關邏輯有程式測試
  覆蓋，BOSS 和已截圖的一般敵人用同一套 sprite 渲染。

## 技術

- Canvas 2D raycasting，內部解析度 800×450
- 純 JavaScript，單一檔案，不需要 build
- Web Audio 合成音樂和音效
- [pixelcore](https://github.com/xikhar/pixelcore) skill 流程

## 製作人員

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Level Design — Ren & 阿晶
- Boss Design — 大雞排王、大香腸王、大牛排王
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
- Special Thanks — 臺灣夜市的小吃攤販們

Thanks for Playing!
