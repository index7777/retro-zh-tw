# 時空幻境 Tales of Destiny（PS1）

目前版本：**v0.3 測試版**（2026-12-26）

## 需要的原版

日版 SLPS-01100（v1.1），Track 1 和 Track 2 兩個 bin。

| Track 1 | |
|---|---|
| 大小 | 518,517,216 byte |
| MD5 | `6331da856f4f051ab5156a7dd9d0f57d` |
| SHA1 | `bdf6dbd5164079e136cdd071fb642681ef4f8c18` |

對不上就不能用。

## 一、套中文補丁

1. 下載 `tales-of-destiny-zh-tw-v0.3.zip`，全部解壓縮。
2. 把原版的 Track 1 拖到「把原版Track1拖到這裡.bat」上放開，等它跑完。原版檔不會被改到。
3. 如果畫面要你處理 Track 2，就把原版 Track 2 複製進來，改名 `tod-zh (Track 2).bin`。
4. 用模擬器開 `tod-zh.cue`。

不是 Windows，或想手動套用：

```
xdelta3 -d -s "原版 Track 1.bin" tales-of-destiny-zh-tw.xdelta "tod-zh (Track 1).bin"
```

套好的 Track 1 SHA1：`669a945a8e3c36645c675d48c216e6eac3baa42f`

## 二、裝高清字包（選用，只支援 DuckStation）

1. 下載 `tales-of-destiny-hd-font-v0.3.zip`，全部解壓縮。
2. 關掉 DuckStation，執行「安裝高清字.bat」。
3. 照畫面上「請調整」的項目改 DuckStation 設定。
4. 重新開遊戲。

## 注意

**不要讀日文版或舊版補丁的即時存檔**，打完一場戰鬥字會變亂碼。請用遊戲內的記憶卡存檔。

## 中文化範圍

- 有：劇情對話、選單、道具與說明、戰鬥、商店、猜拳小遊戲、圖片上的文字。
- 沒有：片頭動畫的歌詞字幕。語音維持日文。

## 已知狀況

- 還沒有人從頭玩到破關，譯文也還在校稿。
- 在 DuckStation 上測試，PS1 實機沒測過。
- 高清字包不含標題背景、地圖、人物和片頭動畫，這些仍是原圖。

## 使用的字型與工具

- 遊戲內字型：WenQuanYi Bitmap Song 11pt（文泉驛點陣宋體），GPL v2.0 附字型嵌入例外。
- 高清字型：Noto Sans CJK，SIL Open Font License 1.1。
- 標誌與猜拳圖放大：4x-UltraSharp（Kim2091），CC BY-NC-SA 4.0。
- 補丁附的 xdelta3 3.0.11：GPL，原始碼在 <https://github.com/jmacd/xdelta-gpl>。
