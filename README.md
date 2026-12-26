# 分鏡圖板與提示詞 Video Storyboard

為指定場景做分鏡圖板同逐格提示詞，角色、服裝、道具、地點連續性逐格核對。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手按場景計劃拆格、寫一對一提示詞、生圖板，再逐格對連續性清單。

## 適用場景
- 已有短片計劃，要逐場分鏡落地。
- AI 影片生成前要圖板加提示詞包。
- 多場景製作怕角色服裝走樣。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/video_storyboard/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「跟我份計劃做第 3 場分鏡，逐格俾埋提示詞。」
- "Storyboard scene 2 as a board with matching generation prompts and continuity checks."

## 限制同安全邊界
- 分鏡係示意，唔等於最終畫面承諾。
- 角色同素材授權先核實，唔冒充真人。
- 公開發布逐次批准。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 agentara/skills「分鏡」用途概念致謝，內容自行撰寫，唔複製原文。

---

## English

Storyboard boards with one-to-one generation prompts per panel, checked against a continuity list for character, wardrobe, props and location.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Storyboard scene 2 as a board with matching generation prompts and continuity checks."

**Limits:** boards are indicative, not a promise of final frames; publishing needs approval each time.

**License:** MIT. Original writing; concept source (agentara/skills) credited in `SKILL.md`, no copied text.
