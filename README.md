# 吉凱爾 V9.1 Alpha — 雷翼試煉
非官方 AION2 走位練習工具。原創低多邊形黑雷翼龍、盔甲角色；不使用原遊戲素材。

## 免費本機啟動
1. 安裝 Node.js 20 或以上：https://nodejs.org/
2. 解壓縮專案，在此資料夾開啟終端機，執行 `npm start`（不需 npm install）。Windows 可雙擊 start-windows.bat。
3. 瀏覽 http://localhost:3000，建立房間。
4. 同一區域網路的團員可使用房主電腦的區網 IP，例如 http://192.168.1.100:3000；只在私人網路允許必要的防火牆連線。

## 免費跨網路練習
在房主電腦安裝官方 cloudflared（https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/），保持 Node 伺服器運作，另開終端機執行 `cloudflared tunnel --url http://localhost:3000`。把實際產生的 HTTPS 網址與房號傳給團員。臨時網址在程序關閉後失效。不要將本機管理服務或其他私有網站一起暴露。

## 免費雲端部署
將本資料夾內容放入自己的 GitHub repository。到 https://dashboard.render.com/ 建立 Web Service，連接 repository，選 Free instance，Build Command: `npm install --ignore-scripts`，Start Command: `node server.js`，Health Check: `/health`。亦可使用隨附 render.yaml Blueprint，確認免費方案後再建立，不新增付費服務。部署完成後使用平台實際提供的網址。免費服務有配額與休眠限制；房間保存在記憶體，重啟後消失。

## 操作
WASD、Q/E、拖曳鏡頭；手機可按方向鍵。選擇 L1–L5 或 R1–R5。房主可切段、重置、復活、調整速度及傷害。每人用自己的瀏覽器加入相同房號。

## 模型規則
12×12；Boss 12點場外；四輪地板線橫、右上左下斜、直、左上右下斜，1格寬；淺黃→中心對稱深黃1秒→紫1秒→消失。第二到第四段地板線轉紫時11個0.2×0.2光點出發，1秒穿越全場，方向依序南北、西東、東西；第五段北南。第2～5段均在啟動前1秒顯示11道紫色光柱，預警不傷害；移動期間維持紫色，抵達對側後消失。總時長14秒。紅圈第二至四段，每位已加入玩家各一，直徑1格，蓄滿後碰到他人人物判定死亡；部分圓重疊可接受。人物半徑暫定0.1格，輪間暫定1秒，第五段先預警1秒再移動1秒。移速可調。空位不生成 AI。伺服器判定，瀏覽器以約20Hz HTTP同步；非WebSocket版本。房間與玩家連線狀態記憶體保存，逾時30秒釋放玩家、1小時清理房間。此為私人訓練原型，不宜視為正式生產服務；未完成瀏覽器實機、網際網路延遲、安全壓力、十人實戰驗證。

## 已測試
Node.js 語法、前端 JavaScript 語法、首頁與健康端點、十名 API 客戶端加入、拒絕第十一名、房主權限、人物座標與機制時鐘同步、連線憑證未出現在共享狀態。未公開部署。

## V9.2 站位部署
房主在訓練場旁填寫 1–10 號玩家 ID，按儲存後同步同房所有玩家。點圖或放大按鈕可檢視完整圖，下載 PNG 包含原始圖及下方 ID 對照。ID 為房間記憶體資料，伺服器重啟後不保留。手機窄螢幕面板位於場地下方。

## 免費公開測試部署
將本資料夾內全部檔案（包含 public 資料夾）上傳至 GitHub repository，於 Render 建立 Web Service 並連接該 repository。Runtime Node、Build Command `npm install --ignore-scripts`、Start Command `node server.js`、Instance Type Free、Health Check `/health`。部署成功後分享實際 onrender.com 網址。免費額度及休眠限制請見 https://render.com/docs/free；避免啟用付費資源。原始站位圖由使用者提供，公開前請確認分享權利。尚未做公開負載測試。

## V9.3 流暢版
- 本地預測、遠端插值及時間軸平滑；伺服器仍負責判定。
- 定期同步由 50ms 改為 100ms，輸入變動時額外同步。
- 預設流暢畫質，可切換完整畫質。
- GitHub 更新 public/index.html、server.js、package.json 後重新部署。
