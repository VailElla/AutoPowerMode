<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# AutoPowerMode

當前版本：v1.3.3

AutoPowerMode 是一個 Windows-only 桌面托盤程式，用於根據當前使用者是否正在使用電腦，自動切換 Windows 電源計劃。

GitHub Release 預設提供小體積的 Windows x64 framework-dependent 釋出包，執行前需要 Windows 已安裝 .NET 8 Desktop Runtime。因為軟體目前沒有購買程式碼簽名證書，Windows 可能提示“未知釋出者”；請僅在確認安裝包來自本倉庫時繼續執行。

程式啟動後不會顯示主視窗，而是常駐系統托盤。使用者空閒達到閾值後切換到空閒電源計劃，重新使用滑鼠或鍵盤後切換回活躍電源計劃。

## 語言

- 首次啟動時，所有中文 Windows 系統文化（`zh-*`）使用簡體中文。
- 中文以外的系統文化統一使用英文。
- 可以隨時開啟 **設定 → 語言**，主動選擇 **跟隨系統語言**、**English** 或 **簡體中文**。
- 語言偏好僅儲存在當前使用者的本地配置檔案中。

## 功能列表

- 啟動後直接進入系統托盤，不自動開啟主視窗。
- 使用 Windows `GetLastInputInfo` 檢測滑鼠和鍵盤空閒時間。
- 預設空閒閾值為 1200 秒；活躍與空閒計劃的檢測頻率都可在 1–60 秒內獨立設定，預設活躍或尚未判定狀態每 30 秒檢測一次，進入空閒計劃後每 1 秒檢測一次，以便使用者回來時快速恢復活躍計劃。
- 提供兩個預設關閉、可獨立勾選的空閒誤觸保護：其他程式宣告 `ES_SYSTEM_REQUIRED`、`ES_DISPLAY_REQUIRED` 或 `ES_AWAYMODE_REQUIRED` 時不應用空閒規則；當前前臺視窗為全屏應用時不應用空閒規則。
- 只在目標狀態變化時呼叫 `powercfg /setactive`，並在報告成功前複核當前計劃 GUID。
- 支援簡短系統通知，區分啟動同步、切換成功、切換失敗和外部電源計劃改動。
- 活躍切換到空閒前需要連續 2 次檢測確認；檢測到使用者輸入後立即恢復活躍計劃。
- 支援暫停/恢復、手動切換、外部覆蓋保護、診斷資訊、當前使用者開機自啟和單例項執行。
- 設定頁使用 Per-Monitor V2 DPI，支援 100%–250% 縮放和跨顯示器動態重排；初始視窗會按內容展開，窄視窗自動改為上下排列且只縱向滾動，底部操作按鈕始終保留顯示。
- 配置和輪轉日誌僅儲存在當前使用者 AppData 目錄。

## 隱私

AutoPowerMode 不包含遙測、分析、廣告 SDK、遠端 API 客戶端、更新信標或後臺上傳程式碼。軟體不會向本專案或任何第三方傳送配置、電源計劃詳情、診斷資訊、日誌、使用者名稱、檔案路徑或裝置資訊。

所有正常處理均在本機完成，包括 Windows 空閒檢測、系統執行狀態讀取、前臺視窗與顯示器邊界比較、`powercfg`、當前使用者開機自啟註冊、配置、診斷和日誌。唯一可能開啟網路地址的功能是使用者主動點選 **GitHub 專案主頁** 按鈕，此操作只會請求 Windows 使用預設瀏覽器開啟本公開倉庫。複製診斷資訊也必須由使用者主動觸發，並且只寫入本機剪貼簿。

日誌有大小與數量上限，並會脫敏 AppData 應用路徑和程式目錄。Release 構建禁用除錯符號，GitHub Actions 只從原始碼構建釋出包，不會打包本機歷史產物。

## 專案結構

```text
AutoPowerMode.sln               Visual Studio / dotnet 解决方案
src/AutoPowerMode/              应用源码
  Configuration/               配置模型与持久化
  Localization/                系统语言判断与界面文本
  Models/                       状态和数据模型
  Policies/                     切换与通知判定规则
  Services/                     Windows 和本地系统服务
  UI/                           托盘、设置和诊断界面
tests/AutoPowerMode.Tests/      纯逻辑自动测试
tests/AutoPowerMode.WindowsUi.Tests/ Windows 专用设置窗口冒烟测试
docs/reviews/                   历史版本审查记录
archive/                        被 Git 忽略的本地构建历史
```

## 構建與測試

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# 仅限 Windows：
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

邏輯測試覆蓋配置遷移、可獨立配置的雙頻檢測策略、空閒誤觸保護、語言選擇與持久化、電源計劃解析、切換策略、通知、DPI 佈局、日誌輪轉與路徑脫敏、開機自啟和外部覆蓋保護。Windows 專用冒煙測試會實際開啟中英文設定視窗並驗證寬窄佈局切換。

## 開源協議與參與貢獻

AutoPowerMode 是採用 [MIT 許可證](LICENSE) 釋出的開源軟體。歡迎提交
問題反饋和聚焦明確的 Pull Request；開發環境與驗證流程請參閱
[CONTRIBUTING.md](CONTRIBUTING.md)。安全漏洞請按照 [SECURITY.md](SECURITY.md)
中的方式私下報告，不要直接建立公開 issue。
