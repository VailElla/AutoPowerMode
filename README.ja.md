<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# AutoPowerMode

現在のバージョン: v1.3.3

AutoPowerModeはWindows専用のシステムトレイアプリケーションで、現在のユーザーがコンピューターを積極的に使用しているかどうかに応じて、Windowsの電源プランを自動的に切り替えます。

GitHub Releasesは、Windows x64フレームワーク依存の小さなパッケージを提供します。Windowsには.NET 8 Desktop Runtimeがインストールされている必要があります。アプリケーションは署名付きコードではないため、Windowsでは「不明な発行元」の警告が表示される場合があります。このリポジトリからパッケージをダウンロードした場合にのみ続けてください。

アプリケーションはシステムトレイから直接起動します。設定されたアイドル閾値の後、アイドル電源プランに切り替わり、キーボードまたはマウスの入力が再開されると、アクティブ電源プランに戻ります。

## 言語

- 初回起動時、すべての中国語版 Windows の言語設定（`zh-*`）は簡体字中国語を使用します。
- すべての非中国語版 Windows の言語設定は英語を使用します。
- **設定 → 言語**を開いて、いつでも**システム言語に従う**、**英語**、または**簡体字中国語**を選択できます。
- 選択した設定は、現在のユーザーの設定ファイル内にローカルに保存されます。

## 特徴

- 起動時にメインウィンドウを開かず、システムトレイで実行する。
- キーボードとマウスのアイドル時間を検出するために Windows の `GetLastInputInfo` を使用する。
- デフォルトでは 1,200 秒のアイドル閾値を使用する。アクティブおよびアイドルプランのチェックは、1～60秒の範囲で個別に設定可能で、アクティブ時は 30秒、まだ分類されていない場合は 1秒、アイドルプランに入った後は 1秒となり、戻された入力によってアクティブプランを迅速に復旧できるようにする。
- 2つの独立した、オプトイン型のアイドル保護を提供するが、どちらもデフォルトでは無効化されている：別のプログラムが `ES_SYSTEM_REQUIRED`、`ES_DISPLAY_REQUIRED`、`ES_AWAYMODE_REQUIRED` を宣言している間はアイドルルールをスキップし、フロントウィンドウがフルスクリーン状態の間はそれをスキップする。
- 対象状態が変更されたときにのみ `powercfg /setactive` を呼び出し、その後、成功を報告する前に有効なプラン GUID を確認する。
- 起動同期、成功した切り替え、失敗した切り替え、外部の電源プラン変更について、簡潔な通知を提供する。
- アイドルプランに切り替える前に、連続した2回のアイドルチェックが必要であり、ユーザーアクティビティは即座に有効なプランを再開する。
- 一時停止/再開、手動プラン切り替え、外部オーバーライド保護、診断、起動登録、シングルインスタンスアクティベーションをサポートする。
- 各モニターのV2 DPIレイアウトを使用し、100%から250%まで対応。ディスプレイ間の動的再レイアウト、コンテンツに合わせた初期サイズ設定、縦方向のみスクロール機能付きの狭いウィンドウスタックレイアウト、常に表示される下部アクションバーも含む。
- 設定情報とログを、現在のユーザーのAppDataディレクトリ内にローカルに保存する。

## プライバシー

AutoPowerModeにはテレメトリ、分析、広告SDK、リモートAPIクライアント、更新ビーコン、バックグラウンドアップロードコードは含まれていません。このプロジェクトや第三者には、設定情報、電源プランの詳細、診断情報、ログ、ユーザー名、ファイルパス、デバイス情報を送信しません。

すべての通常処理はローカルで行われる：Windowsのアイドル検出、システム実行状態の読み取り、フォアグラウンドウィンドウおよびモニターに結びついた比較、`powercfg`、現在のユーザーの起動登録、設定、診断、ログ。ネットワーク宛先を開ける唯一の機能は、ユーザーが発動する**GitHubプロジェクトページ**ボタンであり、これはWindowsにデフォルトブラウザでこの公開リポジトリを開くよう指示する。診断のコピーもユーザー発動であり、ローカルのクリップボードにのみ書き込まれる。

ログは回転によって制限され、AppDataアプリケーションパスおよび実行可能ファイルディレクトリは sanitize されます。Releaseビルドではデバッグシンボルが無効化され、GitHub ActionsビルドではローカルビルドアーティファクトなしでソースからReleaseアーカイブが生成されます。

## プロジェクト構造

```text
AutoPowerMode.sln               Visual Studio / dotnet solution
src/AutoPowerMode/              Application source
  Configuration/               Configuration model and persistence
  Localization/                System-language detection and UI strings
  Models/                       State and data models
  Policies/                     Switching and notification policies
  Services/                     Windows and local-system services
  UI/                           Tray, settings, and diagnostics UI
tests/AutoPowerMode.Tests/      Logic tests
tests/AutoPowerMode.WindowsUi.Tests/ Windows-only Settings UI smoke test
docs/reviews/                   Historical release reviews
archive/                        Git-ignored local build history
```

## ビルドとテスト

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# Windows only:
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

ロジックテストでは、設定移行、独立して設定可能なデュアルレート監視、アイドル保護、言語選択と永続化、電源プランの解析、スイッチポリシー、通知、DPIレイアウト、ログ回転とパスサニタイゼーション、起動登録、外部オーバーライド保護が対象となる。Windows専用のスモークテストでは、ローカライズされた設定画面を開き、ワイドレイアウトおよびコンパクトレイアウトの両方を実行する。

## ライセンスと貢献

AutoPowerModeは、[MITライセンス](LICENSE)の下でリリースされているオープンソースソフトウェアです。
貢献、バグ報告、そして焦点を当てたプルリクエストは歓迎します。開発および検証ワークフローについては
[CONTRIBUTING.md](CONTRIBUTING.md)を参照してください。
セキュリティ脆弱性については、公開Issueを開くのではなく
[SECURITY.md](SECURITY.md)に従ってください。
