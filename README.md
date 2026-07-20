# Roomy Privacy Policy

Roomy（Android、パッケージ名 `com.tr1fecta.roomy`）のプライバシーポリシー公開用静的サイトです。

## ローカルで確認する

依存パッケージやビルド作業は不要です。PowerShellでこのディレクトリへ移動し、次のいずれかを実行します。

```powershell
cd "C:\Users\U\Desktop\roomy-privacy"
python -m http.server 8080
```

ブラウザで `http://localhost:8080` を開きます。Pythonを使用しない場合は、`index.html`を直接ブラウザで開いても確認できます。

## Vercelへ公開する

### Vercel Web画面を使用する場合

1. このディレクトリをGitHubなどのリポジトリへ保存します。
2. Vercelへログインし、`Add New` → `Project`を選択します。
3. 対象リポジトリをインポートします。
4. Framework Presetは`Other`、Build Commandは空欄、Output Directoryは`.`のままデプロイします。
5. 発行されたHTTPS URLでページを確認します。

### Vercel CLIを使用する場合

Vercel CLIを別途導入済みの場合、このディレクトリで次を実行します。

```powershell
vercel
vercel --prod
```

初回実行時の案内に従い、静的サイトとして設定します。このREADME作成時点では、Vercelへのデプロイは実行していません。

## Google Play Consoleへの登録

公開後に発行されたHTTPS URLを、Google Play ConsoleのRoomyの「プライバシーポリシー」欄へ入力してください。登録前に、ログアウト状態やスマートフォンからもページを閲覧できることを確認してください。

## 更新時の注意

Google AdMob、広告同意管理、Google Play Billing、広告削除課金、収集情報、外部送信、クラウド同期などの実装内容が変わった場合は、実際のアプリ仕様に合わせて`index.html`本文と最終更新日を更新してください。Google Play Consoleのデータセーフティ回答とも内容を一致させてください。
