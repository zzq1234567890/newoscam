# nx111/oscam 全部 issue 索引 v12（2026-12-12）
唯一最新版 oscam-2.26.12-12073-pipi-20261212-v12-complete.zip，取代 v11。未實卡驗證（NTIC3 初始化已實卡成功，ECM 待測）。

| # | 標題 | 處置 |
|---|---|---|
|1|備份源碼 PR|PR，非 issue，已關閉|
|2|數碼視訊卡死|v11 已修 Streamguard freeze 三修|
|3|Disable reader emulator|設定問題：上游基底無 emu reader，不會自動加回|
|4|newcamd Nline ncd_key 解析|待樣本：需 CCcam.cfg 樣本行才能定位解析，未猜修|
|5-12|各 PR|PR 非 issue，內容已併入/被上游同步取代|
|13|愛迪德授權失效|v11 已修 Irdeto hexserial-shared EMM filter|
|14|數碼視訊黑屏|同 #16/#51，v11 已修 tag=0|
|15|boxkey 無法保存|v11 已修 boxkey[32] 溢出|
|16|南京數碼視訊黑屏|v11 已修 tag=0|
|17|打招呼|無技術問題|
|18|最新代碼不顯示授權|同 #15，boxkey 溢出修復涵蓋|
|19|DVN boxkey/AuthorizeID|v11 已修溢出+設定提示|
|20|OpenWrt 編譯出錯|上游新基底，舊 commit 問題不適用；需錯誤 log 才能判|
|21|合併 emu r771|上游基底不含 emu，未併入（範圍外）|
|22|Ariva 4K AML patch|缺 patch 來源，阻塞|
|23|emu patch|同 #21|
|24|PowerVU hashmode 15|emu 範圍，未併入|
|25|更新 11431+emu|已同步上游 12073，emu 未併入|
|26|404|不存在|
|27|Nagra CAK7 kill ECM|阻塞：無 kill ECM 樣本，保護設定 blockemm+au=0|
|28|OpenWRT 版本顯示|上游版號 2.26.12-12073 正常顯示|
|29|數碼視訊影音解不出|v11 已修 tag=0|
|30|404|不存在|
|31|streamcard cannot decode|同 #29 重複，v11 已修|
|32/33|天柏 BOXKEY 無法輸入|設定：64 位 hex 無空格；boxkey 溢出已修|
|34|無 smargo 協議|設定：make USE_LIBUSB=1 啟用 smargo（需 libusb）|
|35|NTIC3 支持|v11 已修，實卡初始化成功|
|36|DVN 不能解密|v11 已修 ECM table 0x50 整合|
|37|dvbapi 不請求解密|設定：oscam.dvbapi 加 P:4A30 / I:4AB0；dvbapi 整合已補|
|38|DM500 二進位不能跑|工具鏈相容，需錯誤訊息，阻塞|
|39|Streamguard 3分40卡死|v11 已修|
|40|Streamguard 黑屏|v11 已修 tag=0+時間同步|
|41|404|不存在|
|42|NDS 無畫面|v11 已修 CW2 解密|
|43|同方 CAID 識別|v11 已修 CA02/4A0E+尊重設定|
|44|Ubuntu 工具鏈依賴|文件：裝 libgtk3-nocsd0 zlib1g:i386|
|45|Streamguard BOXID|v11 已修提示，boxid 可選|
|46|天柏 PCSC scr3310 無法讀卡|待同硬體 log；#47 修復可能涵蓋，未驗證|
|47|DVN PCSC not supported|v11 已修 trailer/Lc|
|48|closed NTIC pairing|被 #49 取代，NTIC3 已實作|
|49|4A02 NTIC3|v11 已修，實卡初始化成功|
|50|全智 CAID 1234|診斷框架已加，阻塞待 ATR/APDU 抓包|
|51|Streamguard tag=0|v11 已修|
|52|MULTI2/B-CAS|v11 已修+libaribb25 0.2.10|
|53-55|404|不存在|
