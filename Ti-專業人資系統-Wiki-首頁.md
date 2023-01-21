# Welcome to the Ti-HR wiki!
Project owner: PigeonShogi
# 專案功能詳述
### 資料庫存取
**相依套件：mysql2, sequelize, sequelize-cli**<br>
**相關程式碼所在目錄：migrations, models, seeders**<br>
本專案以MySQL建立資料庫。並善用migration檔、model檔、seed檔建立初始資料。
### 登入及認證機制
**相依套件：bcryptjs,jsonwebtoken,passport,passport-jwt**<br>
**相關程式碼：config/passport.js, middleware/auth.js, controllers/index.controller.js.signIn**<br>
本專案以passport建立認證機制，並選用JWT作為認證方法。<br>使用者的登入密碼則利用bcryptjs進行加鹽雜湊處理。
### 跨來源資源共用設定
**相依套件：cors**<br>
本專案利用套件cors處理跨域存取問題，origin僅加入本地來源及前端伺服器為白名單，確保較高的安全性。
### 電子郵件自動化通知排程
**相依套件：cron, nodemailer**<br>
**相關程式碼：tools/schedule.js, tools/mailer.js**<br>
本專案假設使用情境為系統於每日凌晨五點檢查前一日的出勤狀況。<br>若有員工未曾打卡，則自動在資料庫內建立「無打卡記錄」。<br>
出勤狀況檢查完畢後，藉由套件nodemailer向特定人員發出電子郵件，通知其注意昨日是否有異常出勤狀況。
### 解析csv檔
**相依套件：csv-parse**<br>
**相關程式碼：tools/csv-parser.js**<br>
本專案為考勤系統，因此程式需能分辨哪天是平日或假日，我採用的解決方案是在資料庫中建立 Holidays 資料表，<br>每當需要判定是否為假日時，就讓程式參考 Holidays 資料表。<br>為達上述目的，先從[「政府資料開放平臺 - 中華民國政府行政機關辦公日曆表」](https://data.gov.tw/dataset/14718)取得行事曆csv檔，<br>然後透過 Node.js 的 file system 及套件 csv-parse解析csv檔，<br>並基於解析結果編寫建立資料庫種子檔所需之檔案。
### 產生加密二維碼
**相依套件：bcryptjs, qrcode**<br>
**相關程式碼：tools/qr-code.js**<br>
本專案假設使用情境：使用公司的固定IP或藉由VPN使用公司指定IP的員工才可透過二維碼上下班打卡。