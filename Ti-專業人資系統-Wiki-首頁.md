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
### cron 自動化排程
**相依套件：cron**<br>
**相關程式碼：tools/schedule.js**<br>
本專案假設使用情境為系統於每日凌晨五點檢查前一日的出勤狀況。若有員工未曾打卡，則自動在資料庫內建立「無打卡記錄」。<br>

