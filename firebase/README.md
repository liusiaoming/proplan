# Pro Plan（Google 登入版）部署說明

## 一、Firebase 主控台（約 10 分鐘）
1. 打開 https://console.firebase.google.com → 新增專案（例：pro-plan），Google Analytics 可關閉。免費 Spark 方案即可。
2. Authentication → 開始使用 → 登入方式 → Google → 啟用 → 選支援 email → 儲存。
3. Firestore Database → 建立資料庫 → 位置選 asia-east1（台灣）→ 正式版模式。
4. 專案設定（齒輪）→ 一般 → 你的應用程式 → 網頁 </> → 取個名字 → 複製 firebaseConfig。

## 二、填設定
打開 public/config.js：
- ownerEmail：填你的 Gmail（擁有者，可管理成員）
- firebase：把剛複製的 apiKey、authDomain、projectId… 貼進去

## 三、部署（電腦終端機）
先安裝 Node.js（https://nodejs.org，選 LTS）。在這個資料夾裡執行：

    npm install -g firebase-tools
    firebase login
    node setup.js
    firebase deploy --only hosting,firestore

完成後網址是 https://你的專案ID.web.app

## 四、開通成員
用你的 Gmail 登入 → 右上角「成員」→ 輸入對方 Gmail，選「編輯者」或「檢視者」。
對方打開網址、用 Google 登入即可。沒被加入的帳號會看到「尚未開通」。

## 五（選用）照片上傳
Firebase 規定 Storage 需要 Blaze 方案（需綁信用卡，免費額度內不收費）。
1. 升級 Blaze → Storage → 開始使用。
2. config.js 的 storage 改成 true。
3. 執行：node setup.js，再 firebase deploy --only hosting,storage

## 注意
- 在 LINE 內建瀏覽器開啟時 Google 會擋登入，請改用 Safari 或 Chrome。
- 修改內容後重新執行 firebase deploy --only hosting 即可更新網站。
