# 唱歌測試（2026-11-27）

全部是原創歌詞，沒有使用任何既有歌曲的詞、曲或錄音，也沒有模仿真實歌手。

歌詞：
> 凌晨兩點的螢幕還亮著，編譯又失敗了第三次。咖啡涼了，貓也睡了，只有我還在等那一行綠色的字。

| 檔案 | 怎麼做的 | 結果 |
|---|---|---|
| `sing-probe_gemini-3.8-flash-tts_d1.mp3` | Gemini 3.8 Flash TTS，D1，style 寫「用唱的…慢板台灣流行抒情歌…清唱」 | 21 秒清唱。Gemini 盲聽判定是「唱」、有清楚旋律、音準 4/5。Breeze CER 5%（「編譯」→「便已」）。 |
| `sing-probe_gemini-3.8-flash-tts_fin-f.mp3` | 同上，FIN_F | 沒有唱，是輕聲念出來的（盲聽判定 speaking） |
| `sing-probe_lyria-3-clip-preview_original-lyrics.mp3` | Lyria 3 Clip（`lyria-3-clip-preview`），prompt 寫曲風、配器、男聲，並附上歌詞 | 30 秒，鋼琴加弦樂伴奏，男聲照歌詞唱，API 回傳逐句時間軸。Breeze CER 8%（「編譯又」→「便雲遊」）。Gemini 盲聽：歌詞清楚 4、人聲 3、編曲 3，「人聲高頻有合成感」。口音是否偏大陸腔，要請人耳判斷。 |

觀察：
- TTS 唱歌不穩定：同一句 style，D1 會唱、FIN_F 只會念，沒有伴奏，也不能指定旋律。
- Lyria 可以接受中文原創歌詞，一次生成完整的伴奏加人聲，輸出 44.1 kHz 立體聲 mp3。每段 30 秒約 0.04 美元，完整歌曲（Pro）約 0.08 美元（第三方整理的價格，以 Google 定價頁為準），所有輸出都帶 SynthID 浮水印。
- 兩個都不能指定旋律，也不能用既有歌曲當參考音檔。
