# Kunimi

Windows 監控影像檢視器。用序號或位址連上錄影主機，就能看即時畫面和之前的錄影，不需要瀏覽器外掛。

*English: Kunimi is a free CCTV viewer for Windows. It connects to a recorder by serial number or IP address for live view and playback, and also plays local recordings. The interface is in Traditional Chinese.*

## 下載

到 [最新版本](https://github.com/kizaki-R/Kunimi/releases/latest) 下載 `Kunimi-Setup` 開頭的安裝檔，執行後照著畫面做。

需要 64 位元的 Windows 10 或 11。只裝到你自己的帳號，不需要系統管理員權限。

安裝檔沒有數位簽章，Windows 可能顯示「已保護您的電腦」。請確認檔案是從這裡下載的，再按「其他資訊」→「仍要執行」。

## 功能

- 同時看 1 到 16 格即時畫面，可以加入多台主機，斷線會自動重連
- 點頻道清單直接切換，雙擊放大一格，滾輪局部放大
- 依日期回放主機上的錄影，最多 4 格同步
- 截圖、錄影，或從錄影裡擷取一段存成 MP4
- 開啟電腦裡的影片檔，可以調整倍速、倒轉和逐格看

第一次開啟時，嚮導會一步步帶你加入錄影主機。請先準備主機的序號或位址，以及登入主機的帳號密碼。按 F1 可以看快速鍵。

截圖預設存在「文件\Kunimi\Screenshot」，錄影與片段存在「文件\Kunimi\ScreenRecorder」，可以在設定裡更改。

## 使用前請知道

- 目前只在一台錄影主機上用序號連線完整測過，其他機型和韌體不保證能連。
- 主機送出 H.265 時，Windows 需要「HEVC 視訊延伸模組」，請到 Microsoft Store 安裝，可能要付費。安裝程式會檢查並提醒。
- 用序號連線時，會向原廠的伺服器送出設備序號與你的網路位址，用來找到設備。無法直接連上時，登入與影像資料會由原廠的伺服器轉送。
- 連線的加密方式由設備決定。部分舊韌體會用明文傳送密碼，請不要和其他服務用同一組密碼；在不信任的網路請使用 VPN。
- 選擇記住的密碼存在 Windows 認證管理員。
- 截圖和錄影沒有加密，請自行保管。
- 程式沒有遙測，不會把使用紀錄傳出去。
- 只用在你自己擁有，或已獲授權管理的設備。

## 回報問題

請到 [Issues](https://github.com/kizaki-R/Kunimi/issues)。**不要貼上設備的 IP、序號、帳號、密碼或監控畫面。** 安全問題請依 [SECURITY.md](SECURITY.md) 私下回報。

## 授權

Kunimi 是免費軟體，不是開源軟體，原始碼不公開。個人和公司都可以免費使用，也可以把安裝檔原樣分享給別人；不可以販售，也不可以修改後再散布。詳見 [LICENSE](LICENSE)。

第三方元件與字型各有自己的授權，見 [NOTICE](NOTICE) 和 [licenses](licenses)。

Kunimi 是獨立專案，與任何錄影主機或攝影機廠商沒有隸屬或背書關係。
