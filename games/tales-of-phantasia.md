# 時空幻境：幻想傳奇 Tales of Phantasia（PS1）

目前版本：**v0.2 測試版**（2026-12-27）

## 需要的原版

日版 SLPS-01770，一個 bin。

| Tales of Phantasia (Japan).bin | |
|---|---|
| 大小 | 612,778,320 byte |
| MD5 | `611940c88db0b48d87413bcf9e69cd2e` |
| SHA1 | `7d182ea8ce547ad3b10229a5fae45fbcd27d950a` |

對不上就不能用。廉價版（SLPS-91210）沒有測過。

## 一、套中文補丁

1. 下載 `tales-of-phantasia-zh-tw-v0.2.zip`，全部解壓縮。
2. 把原版的 bin 拖到「把原版bin拖到這裡.bat」上放開，等它跑完。原版檔不會被改到。
3. 用模擬器開 `phantasia-zh.cue`。

不是 Windows，或想手動套用：

```
xdelta3 -d -s "原版.bin" tales-of-phantasia-zh-tw.xdelta "phantasia-zh.bin"
```

套好的 bin SHA1：`85efd85a1712a39c5043ab5eb5784fcce7c6b9db`

## 二、裝高清字包（選用，只支援 DuckStation）

1. 下載 `tales-of-phantasia-hd-font-v0.2.zip`，全部解壓縮。
2. 關掉 DuckStation，執行「安裝高清字.bat」。
3. 照畫面上「請調整」的項目改 DuckStation 設定。
4. 重新開遊戲。

如果你改過 DuckStation 的材質資料夾，請自己把 `textures` 裡的 `SLPS-01770` 複製到那個資料夾。

## 注意

**不要讀日文版或舊版補丁的即時存檔**，字會變亂碼。請用遊戲內的記憶卡存檔。

## 中文化範圍

- 有：劇情對話、選單、道具與說明、招式、料理、稱號、戰鬥、怪物圖鑑、標題選單、圖片上的文字。
- 多加的：按 SELECT 的閒聊原本只有語音，這版加了字幕。
- 沒有：語音維持日文；記憶卡裡的存檔名稱維持日文；開場名單的聲優姓名照原樣。

## 已知狀況

- 還沒有人從頭玩到破關。
- 這些沒測過：商店、旅店、升級、讀檔、圖鑑、世界地圖的店家一覽、敵人的招式名、PS1 實機。
- 主角名字取滿 6 個字，主選單的名字會碰到 HP。
- 高清字包不含標題背景、地圖和人物；是／否泡泡、城鎮店名、戰鬥指令圖、開場的配音名單也還是原本的解析度。

## 參考資料

- 閒聊的日文參考了網站「マジェスティックファンタジアン」的[逐字稿](https://www.mj-phantasian.net/top/fc/fc.html)，特此感謝。

## 使用的字型與工具

- 遊戲內對話：WenQuanYi Bitmap Song（文泉驛點陣宋體），GPL v2.0 附字型嵌入例外。
- 遊戲內選單：Fusion Pixel 12px，SIL Open Font License 1.1。
- 標題選單與高清字：Noto Sans CJK、Noto Serif CJK，SIL Open Font License 1.1。
- 標誌放大：Real-ESRGAN，BSD 3-Clause。
- 補丁附的 xdelta3 3.0.11：GPL，原始碼在 <https://github.com/jmacd/xdelta-gpl>。

## 更新紀錄

- v0.2（2026-12-27）：閒聊字幕依逐字稿校正 26 段。
- v0.1（2026-12-27）：第一個公開測試版。
