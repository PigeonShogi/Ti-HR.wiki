# Welcome to the Ti-HR wiki!
Project owner: PigeonShogi
# 專案功能詳述
### 資料庫存取
**相依套件：mysql2, sequelize, sequelize-cli**<br>
本專案以MySQL建立資料庫。
### 登入及認證機制
**相依套件：bcryptjs,jsonwebtoken,passport,passport-jwt**<br>
本專案以passport建立認證機制，並選用JWT作為認證方法。<br>使用者的登入密碼則利用bcryptjs進行加鹽雜湊處理。
### 跨來源資源共用設定
**相依套件：cors**<br>
