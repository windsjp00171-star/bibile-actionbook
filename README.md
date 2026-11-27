# 聖經互動全書

讀經時看不懂的專名、世系，點開就懂：👉 https://bibile-actionbook.vercel.app

- 脈絡感知標註引擎，四層消歧義自動判斷同名不同人（例如兩位約蘭王）
- 本章世系 SVG 樹狀圖，地名卡片內嵌互動地圖
- 三層快取（字典、資料庫、AI）壓低成本
- 改動前後跑全本標註回歸檢查，只列出真正消失的標註

對聖經不能含糊：準確優先於數量。三千三百多個詞條都對著經文原字核對；位置不詳、關係不確定的，寧可不標，不亂猜。

技術：Python Flask（`app.py`）、Supabase、部署在 Vercel。部署步驟見 [DEPLOY.md](DEPLOY.md)。

---

作者 EMMARK 的其他作品與履歷：[作品集](https://windsjp00171-star.github.io/CLAUDE-DESIGN/)
