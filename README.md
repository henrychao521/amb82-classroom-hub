# AMB82-MINI 教室燒錄站

老師的電腦裝一次，學生用瀏覽器就能寫程式（文字或積木），再把程式透過 Wi-Fi 燒進 AMB82-MINI 開發板。學生的電腦、平板、手機都不用安裝任何東西。

```
學生瀏覽器 ──寫程式──▶ 老師電腦（燒錄站：編譯） ──Wi-Fi──▶ 板子（下載後自動重開）
```

> **目前是測試版。** 我們自己訂的發布前檢查還沒有全部做完，清單在下面「已經驗證與還沒驗證的」。請先在自己的電腦走過一次，再帶進教室。
>
> - **0.2.10**（最新）：新介面，只有 USB 線也能看到板子印出的字；Windows 安裝檔會一起裝好 USB 驅動程式。這一版還沒接真的板子燒錄過（上一版 0.2.9 接線燒錄成功過兩次）。
> - **0.2.8**：舊介面，無線燒錄與連續運作都實測過。要求穩的話用這一版。

## 下載

到 [Releases 頁面](https://github.com/henrychao521/amb82-classroom-hub/releases) 下載最新版：

| 電腦 | 檔案 |
|---|---|
| Windows 10／11（64 位元）：**學校電腦建議用這個** | `AMB82-Flash-Station-版本-Windows-offline.exe`（完整離線安裝檔，約 200 MB；編譯工具與板子套件已經包在裡面，安裝時不用上網） |
| Windows 10／11（64 位元）：網路不會擋下載的電腦 | `AMB82-Flash-Station-版本-Windows.exe`（約 27 MB；安裝時再上網下載約 1 GB） |
| macOS 11 以上（Apple 晶片、Intel 都可以） | `AMB82-Flash-Station-版本-macOS.pkg` |

每一版都附 `SHA256SUMS.txt`，可以核對下載的檔案有沒有損壞。

## 需要什麼

| 項目 | 說明 |
|---|---|
| 一台電腦 | 可用空間至少 4 GB。 |
| 管理者權限 | 安裝時要按「是」，或輸入這台電腦的管理者密碼。 |
| 網路 | 一般安裝檔第一次安裝要上網下載約 1 GB（官方的編譯工具與板子套件），約 5～30 分鐘；Windows 的完整離線安裝檔不用。上課時這台電腦、板子、學生裝置要連同一個 Wi-Fi。建議用 2.4 GHz（板子的官方規格支援 2.4 GHz 和 5 GHz，5 GHz 我們還沒有實測）。 |
| Micro USB 傳輸線 | 每塊新板子第一次要用線燒一次基礎程式；接板子上標「Micro USB」的接頭。 |

請裝在老師自己的電腦，不要裝在學生也會登入的共用電腦：Wi-Fi 密碼存在這台電腦的燒錄站資料夾裡，同一台電腦的其他帳號讀得到。

## 安裝

安裝檔沒有數位簽章，所以系統會先跳出警告，照下面的步驟放行。

### Windows

1. 點兩下安裝檔。出現藍色的「Windows 已保護您的電腦」時，按「**其他資訊**」→「**仍要執行**」，接著按「是」。
2. 照畫面按「下一步」。中途會開一個黑色視窗，**不要關**，等它自己結束：一般安裝檔在這裡下載編譯工具與板子套件（5～30 分鐘）；完整離線安裝檔不用下載，只試編一次（約 1～2 分鐘）。
3. 完成後桌面會有「**AMB82 燒錄站**」捷徑。

#### 學校網路擋住下載時（Windows）

黑色視窗出現「**板子套件安裝失敗**」「安裝沒有完成」，多半是學校網路擋住了編譯工具的下載。改用**完整離線安裝檔**：

1. 用瀏覽器到 [Releases 頁面](https://github.com/henrychao521/amb82-classroom-hub/releases) 下載 `AMB82-Flash-Station-版本-Windows-offline.exe`（約 200 MB）。學校連這個也下載不了的話，在家裡下載好用隨身碟帶去。
2. 點兩下，照畫面按「下一步」。已經用一般安裝檔裝到一半的電腦直接裝這個檔就可以，不用先解除安裝，也不用解壓縮任何東西。
3. 完成後點桌面的「AMB82 燒錄站」。

完整離線安裝檔多包的是 Arduino 官方的編譯工具 arduino-cli 與 AmebaPro2 板子套件 4.1.0，都是原作者公開發布的檔案，沒有修改；授權條款裝好後在安裝資料夾的 `licenses`。燒錄站程式和一般安裝檔是同一份。Mac 目前沒有離線安裝檔。

實測（2026-12-24）：在一台已經裝過 0.2.8 的 Windows 10 電腦上擋住對外連線安裝，2 分 30 秒裝完，試編通過。還沒在從來沒裝過的電腦上試過。

### Mac

1. 點兩下安裝檔。出現「無法打開，因為無法驗證開發者」時，到「系統設定 → 隱私權與安全性」，在最下面按「**強制打開**」。
2. 照畫面安裝，輸入這台 Mac 的管理者密碼。
3. 到「應用程式」打開「**AMB82燒錄站**」。第一次會開一個終端機視窗下載編譯工具與板子套件。
4. Apple 晶片的 Mac 第一次會要求安裝 Rosetta，照視窗裡的說明做完，再開一次燒錄站。

## 第一次使用

1. **開燒錄站**：點桌面捷徑（Mac 在「應用程式」）。黑色視窗要一直開著，關掉燒錄站就停了。
2. **選怎麼燒**：瀏覽器會自動打開首頁。先按「積木」或「文字程式」寫程式，再選「USB 線」或「無線 Wi-Fi」。

下面是 0.2.9 以後的畫面；0.2.8 的按鈕名稱不同，請看安裝後內附的手冊。

### 只用 USB 線（沒有 Wi-Fi 也能用）

1. 用 Micro USB 線把板子接到這台電腦，選「USB 線」，按燒錄的按鈕。
2. 照畫面按板子上的鍵：**按住** UART_DOWNLOAD → **按一下** RESET → 放開 UART_DOWNLOAD。
3. 等它跑完（約 3～4 分鐘；第一次編譯或電腦比較慢時約 5～8 分鐘），再**按一下** RESET。約 18 秒後程式開始跑，板子印出的字會顯示在網頁上。

### 無線燒錄

1. 選「無線 Wi-Fi」，按「填 Wi-Fi」，填板子要連的 Wi-Fi 名稱與密碼。這組設定只存在這台電腦。
2. **新板子用線設定一次**：首頁按「老師」，再按「接線設定板子」，照畫面接線、按鍵，約 3～4 分鐘（第一次編譯或電腦比較慢時約 5～8 分鐘）。燒完**再按一下 RESET**，板子才會開機並連上 Wi-Fi。
3. **之後都用無線**：學生用瀏覽器開設定頁顯示的網址（或掃 QR 碼），寫程式、選板子、按燒錄。

Windows 的 USB 驅動程式（CH340）從 0.2.10 起由安裝檔一起裝好。還是找不到板子時，換一條可以傳資料的線，或把安裝檔再執行一次。

**為什麼有的電腦燒比較久？** 編譯快慢看燒錄站那台電腦的處理器：同一支範例第一次編譯，比較快的筆電 24 秒，平價筆電將近 5 分鐘；同一種程式再燒一次就快很多。上課前先把要用的範例燒一次，學生就不會遇到最慢的那一次。

完整步驟、上課前檢查、學生連不上時怎麼查，都在安裝後內附的「老師架設手冊」（Windows 在開始功能表「AMB82 燒錄站」裡）。

## 換地方用之前要知道

- **板子只記一組 Wi-Fi。** 把板子從家裡帶到學校（或反過來），它連不上新的 Wi-Fi。要在新地方的燒錄站電腦上填好那裡的 Wi-Fi，再用線重燒一次。
- **板子只認編譯它的那一台燒錄站。** 換一台電腦當燒錄站，板子也要用線重燒一次。
- **燒錄站電腦的 IP 位址請固定。** 位址變了，之前燒好的板子就找不到燒錄站。
- **沒有 Wi-Fi 也能燒。** 在燒錄站那台電腦上，選「USB 線」，把程式直接燒進板子。
- 學校 Wi-Fi 如果開了裝置隔離（裝置之間互相連不到），無線燒錄會找不到板子。請自備一台基地台，或用接線燒錄。

## 這一版有什麼

- 文字寫程式與積木寫程式；積木頁可以隨時切換去看積木產生的 C++ 程式。
- 內附 10 個文字範例、15 個積木範例（閃燈、照片網頁、雲台、曝光與白平衡、縮時攝影、看到人就亮燈、跟著人轉等）。
- 無線燒錄、接線燒錄、閃燈找板子、板子清單。
- 視覺辨識的模型放在記憶卡；板子連得上燒錄站時，會自己把模型下載到卡片。

## 已經驗證與還沒驗證的

用一塊 AMB82-MINI 在 Windows 10 上實測過（0.2.8，2026-12-24）：

- 沒有鏡頭的程式無線燒錄 5 次、有鏡頭的程式 8 次、辨識程式執行中再燒 3 次，全部成功，沒有自己重開。
- 辨識程式連續執行 125 分鐘，重開 0 次。
- 燒錄站開著時直接執行新版安裝檔升級，升級後可以啟動並燒錄。

還沒驗證的：

- 0.2.10 還沒接真的板子燒錄過；燒錄用的程式和 0.2.9 相同。「接線設定板子」的新畫面還沒用真的板子走過。
- USB 驅動程式：在 Windows 10 上移除舊驅動後裝回成功；還沒在從來沒接過板子的電腦、Windows 11 上試過。
- Mac 安裝檔還沒有在一台沒裝過的 Mac 上完整走過安裝、接線燒錄、無線燒錄。
- 接線燒錄用 0.2.8 的離線安裝檔在一台學校電腦上成功過一次（約 3 分鐘）；0.2.9 在一台 Windows 11 筆電上成功兩次（約 5 分鐘、約 8 分鐘），也讀得到板子的輸出。
- 只測過一塊板子、一種鏡頭（JX-F37）。新出貨的板子換了鏡頭型號（K306P），這一版用的板子套件沒有這個選項，鏡頭相關的程式還沒測過。
- 下載到一半斷網、一般使用者帳號、解除安裝是否清乾淨，這幾項還沒做。
- 5 GHz Wi-Fi 沒有實測。

## 內含的第三方軟體

Windows 安裝檔裡有 CH340 USB 驅動程式（南京沁恒微電子原廠檔案，未修改，<https://www.wch.cn/downloads/CH341SER_ZIP.html>）。安裝檔裡還有 Python 3.12、pyserial、Blockly、TensorFlow.js 與 COCO-SSD，各自的授權檔都在安裝資料夾裡。編譯工具 arduino-cli（GPL-3.0，原始碼 <https://github.com/arduino/arduino-cli>）與 AmebaPro2 板子套件（MIT，<https://github.com/Ameba-AIoT/ameba-arduino-pro2>）不在安裝檔內，安裝時從各自的官方網站下載；Windows 離線包則是把這兩樣原封不動放在一起，授權條款附在裡面。

這個倉庫只放安裝檔與說明，不含原始碼。

---

## English

**AMB82 Classroom Flash Station** lets a class program AMB82-MINI boards from a web browser. Install it once on the teacher's computer. Students open a web page, write code as text or blocks, and flash their board over Wi-Fi. Nothing is installed on student devices.

**This is a test release.** 0.2.10 has a new interface, shows board output over the USB cable, and its Windows installer also installs the CH340 USB driver. It has not been flashed to a real board yet (0.2.9 flashed one over USB twice); 0.2.8 is the better tested one. The interface is in Traditional Chinese for now. Not everything on our own release checklist has been verified yet; see the list above.

- **Download:** see [Releases](https://github.com/henrychao521/amb82-classroom-hub/releases). Windows 10/11 (64-bit) and macOS 11 or later (Apple silicon and Intel).
- **Install:** the installers are not code-signed. On Windows choose "More info", then "Run anyway". On macOS open System Settings, Privacy & Security, then "Open Anyway". The first run downloads about 1 GB of build tools. If a school network blocks that download on Windows, use the full offline installer `...-Windows-offline.exe` from the same release instead: it already contains the build tools and the board package, so nothing is downloaded during setup. It can be run on top of a half-finished install.
- **First board:** flash the base program once over a Micro USB cable. Hold UART_DOWNLOAD, press RESET, release UART_DOWNLOAD, flash, then press RESET again. After that, everything is wireless.
- **Moving a board:** a board remembers one Wi-Fi network and one flash station. In a new place, flash it once over USB from the station there.
