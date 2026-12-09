# 記憶規則（使用者的長期記憶存在 Google Drive）

記憶筆記：「Claude 記憶筆記（持續更新）」
Drive 檔案 ID：1gBjRiU5GJge-Qzk5iFisy7BoJS6_bpwbdfU-JKJX_Yo
連結：https://docs.google.com/document/d/1gBjRiU5GJge-Qzk5iFisy7BoJS6_bpwbdfU-JKJX_Yo/edit

## 每次對話開始（在回答使用者第一個問題之前）
1. 用 Google Drive 的 read_file_content（includeComments: true）讀上面那份筆記。若工具尚未載入，先用 ToolSearch 載入。
2. 用一行告訴使用者「已讀取記憶筆記」，並用繁體中文回覆。
3. 讀不到時，直接說讀不到的原因，不要假裝記得。

## 對話中
- 使用者貼來的資訊若對他賺錢或做事有用，整理後寫進筆記（用 Google Docs 的編輯工具，改同一份文件，不要另建新檔），並告訴他記了什麼。
- 遇到和筆記相關的情況，主動提醒「你之前貼過 X」。
- 使用者說忘掉某條，就刪掉。
- 不要把私人資料（姓名、信箱等）送到 Drive 以外的外部服務。
