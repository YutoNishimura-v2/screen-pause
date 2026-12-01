# App Store 提出チェックリスト

提出版は **1.0.0（ビルド1）**。日本価格は確定済み（月額 ¥600・年額 ¥4,800）。公開URL、審査連絡先は所有者が確定します。公開前に、選定済みアイコンを含むMacでのアーカイブと署名済み実機ビルドを確認します。

## 現在の権限・検証ステータス（2026-12-01 時点）

- **Screen Time / Family Controls 配布権限（Entitlement）**: **未申請・未承認**（Account Holder による申請が必要。申請対象は下表の 5 ID。ウィジェットは App Group のみで対象外。シミュレータビルドと実機の開発署名は申請前でも実施可能だが、TestFlight と App Store 配布署名には配布承認が必須）
- **購入テスト状態**: **ローカル設定のみ完了・実機／Sandbox 未確認**（`ScreenPause.storekit` と `--storekit-test` で構成済み。App Store Connect への商品登録と TestFlight / Sandbox での購入・復元テストは未実施）
- **最新 390px 画面撮影 CI**: **タイムアウト上限を 240 秒へ修正済み・`main` 反映後の再実行待ち**（run `46235658224` で `testDarkScreens` がコールドスタート込み 153.294 秒かかり 120 秒上限を超過して失敗したため修正）

## 提出までの残タスク一覧

凡例: **[所有者のみ]**＝Apple Developer / App Store Connect / Mac 実機 / 公開判断など所有者本人の操作が必須 / **[作業者・所有者]**＝作業者が下準備を行い所有者が確認・反映

| # | 項目 | 担当 | 予定日 | 根拠・前提条件 |
| --- | --- | --- | --- | --- |
| 1 | [ ] **CI 撮影の成功と最新 390px 画面の公開確認** | [作業者・所有者] | 未確定 | run `46627325549` (`25a802a`) でコールドスタート時の `testDarkScreens` が `ScreenshotTests.swift:497` にて `setup-demo-app-video` の値を非同期反映前に読み `"未選択"` で失敗。`SetupView.init` で初回描画前に `demoSelection` を初期化し、`ScreenshotTests` の非同期デモ状態読み取りを predicate 待機に修正後の `main` 反映待ち |
| 2 | [ ] **開発者アカウント・有料契約・税務・銀行設定** | [所有者のみ] | 未確定 | Apple Developer Program 登録、Account Holder による有料アプリ契約・税務・銀行口座設定の着手日に依存（審査に数日見込む） |
| 3 | [ ] **識別子登録と Family Controls 配布承認の取得** | [所有者のみ] | 未確定 | #2 完了後に Account Holder が申請対象 5 ID ごとに配布承認を申請する必要があり、Apple 側の承認日数が外部要因のため未確定 |
| 4 | [ ] **GitHub 公開と規約・サポート URL の公開確認** | [所有者のみ] | 未確定 | 過去コミットの検索語誤判定による公開保留の解消判断と、公開ブランチでの GitHub Pages（`/docs`）設定・サポート URL 確定日に依存 |
| 5 | [ ] **App Store Connect 商品登録・価格・無料体験設定** | [所有者のみ] | 未確定 | #2（有料契約）完了後に App Store Connect で 2 商品・同一サブスクリプショングループ・14日間無料体験を手動登録する着手日に依存 |
| 6 | [ ] **Mac での XcodeGen・署名・Release アーカイブ検証** | [所有者のみ] | 未確定 | Mac 実機での作業着手日に依存。開発署名ビルドは先行可だが、配布アーカイブは #3（配布承認）と #4（`SCREEN_PAUSE_LEGAL_BASE_URL`）の完了が前提 |
| 7 | [ ] **購入テスト（StoreKit ローカル → TestFlight / Sandbox）** | [所有者のみ] | 未確定 | ローカル `--storekit-test` は #6 の Mac 環境で即時可。購入テスト完全版（TestFlight / Sandbox の購入・復元・失効・自動更新）は #3・#5・#6 完了後 |
| 8 | [ ] **実機 QA（Screen Time / シールド / 待機 / レポート / ウィジェット）** | [所有者のみ] | 未確定 | 所有者の実機 iPhone での確認着手日に依存（開発署名ビルドにより #3 の配布承認前でも先行実施可能） |
| 9 | [ ] **メタデータ確認・審査用画像作成・App Store 提出** | [作業者・所有者] | 未確定 | #1〜#8 の完了が前提。`metadata.ja.json` と `review-notes.ja.md` への段階的待ち時間追記を反映後、所有者が App Store Connect から提出 |

## 残タスクの詳細チェックリスト

- [ ] **CI 撮影（[作業者・所有者] / 予定日: 未確定）**　`main` 反映後の `画面の撮影` ワークフローが成功し、`ci-shots` ブランチの `index.md` にライト・ダーク各7枚（390px）が公開されたことを確認する。
- [ ] **開発者アカウント（[所有者のみ] / 予定日: 未確定）**　Apple Developer Programに登録し、Account Holderで契約を確認する。有料販売用の契約、税務、銀行情報も設定する。 [Apple Developer Program](https://developer.apple.com/programs/) · [App Store Connect](https://appstoreconnect.apple.com/)
- [ ] **識別子・配布権限（[所有者のみ] / 予定日: 未確定）**　下表の6 ID（ウィジェットを含む。うち申請対象は5 ID）とApp Groupを登録し、申請対象5 IDはAccount HolderがIDごとに配布承認を申請する。承認後に配布プロファイルへ反映する。 [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/) · [Appleの拡張別申請手順](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement)
- [ ] **規約とサポート（[所有者のみ] / 予定日: 未確定）**　公開リポジトリの公開ブランチでGitHub Pagesのソースを `/docs` に設定する。公開された `legal/privacy.html` と `legal/terms.html` をログアウト状態で開く。連絡可能なAppサポートURLを登録し、購入画面と「設定」から実URLを開ける署名済みビルドを確認する。 [GitHub Pagesの公開設定](https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [ ] **商品と価格（[所有者のみ] / 予定日: 未確定）**　下表の2商品を登録し、日本の価格（月額 ¥600・年額 ¥4,800）と地域別の価格を設定する。月額・年額は同じサブスクリプショングループの同じレベルに置き、年額に対象者向けの2週間無料オファーを設定する。初回の2商品はアプリ版と一緒に審査へ送る。 [サブスクリプションの登録](https://developer.apple.com/help/app-store-connect/manage-subscriptions/offer-auto-renewable-subscriptions/) · [アプリ内課金の提出](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-in-app-purchase/)
- [ ] **Mac アーカイブ・購入テスト・実機 QA（[所有者のみ] / 予定日: 未確定）**　下記「署名・提出時の照合」手順 1〜4 に沿って、アイコン照合・Release アーカイブ検証・StoreKit / TestFlight 購入テスト・`docs/qa-states.md` の実機確認を実施する。
- [ ] **署名・提出（[所有者のみ] / 予定日: 未確定）**　App Store Connectで日本語掲載文（必要に応じ段階的待ち時間を追記）、公開プライバシーURL、App Privacy、審査メモ、連絡先、年齢制限、スクリーンショット（キャプション付与済み）、各商品の審査用画像を登録して提出する。 [App Store Connect](https://appstoreconnect.apple.com/) · [提出手順](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/)

## 配布対象の識別子

App Group は `group.jp.screenpause.app`。本体・監視・表示・操作・ウィジェットの5 IDに追加する。レポート拡張にはFamily Controlsのみを付ける。配布承認は下表の申請対象5 IDそれぞれの状態を確認する。

| 対象 | バンドル ID | Family Controls の配布申請 |
| --- | --- | --- |
| アプリ本体 | `jp.screenpause.app` | 未申請・未承認（[申請](https://developer.apple.com/contact/request/family-controls-distribution)） |
| 制限の監視 | `jp.screenpause.app.monitor` | 未申請・未承認（[申請](https://developer.apple.com/contact/request/family-controls-distribution)） |
| シールドの表示 | `jp.screenpause.app.shield` | 未申請・未承認（[申請](https://developer.apple.com/contact/request/family-controls-distribution)） |
| シールドの操作 | `jp.screenpause.app.action` | 未申請・未承認（[申請](https://developer.apple.com/contact/request/family-controls-distribution)） |
| 利用時間レポート | `jp.screenpause.app.report` | 未申請・未承認（[申請](https://developer.apple.com/contact/request/family-controls-distribution)） |
| ウィジェット | `jp.screenpause.app.widgets` | 対象外。App Groupのみ。 |

## 商品（確定価格）

| 商品 | 商品 ID | 種別 | 日本の価格 |
| --- | --- | --- | --- |
| ひと呼吸 Pro 月額 | `jp.screenpause.app.pro.monthly` | 1か月・自動更新 | ¥600／月 |
| ひと呼吸 Pro 年額 | `jp.screenpause.app.pro.yearly` | 1年・自動更新・14日間無料体験 | ¥4,800／年（月額比 約33%お得） |

## 署名・提出時の照合

1. `node tools/app-icon.mjs` で採用案 A の通常・ダーク・色合い調整の登録を照合する。差し替え時は `docs/icon/chosen.txt` に選んだ v2 の案を小文字1文字で記入し、Chromium がある環境で `node tools/app-icon.mjs --write` を実行する。 [掲載用アイコン](app-store/icon-brief.ja.md)
2. MacでXcodeGenからプロジェクトを生成する。配布ターゲット6つの署名チームをそろえる。本体ターゲットのReleaseビルド設定に `SCREEN_PAUSE_LEGAL_BASE_URL` を追加し、GitHub Pagesの `legal` ディレクトリのHTTPS URL（末尾にファイル名を含めない）を指定する。自動署名で配布プロファイルを更新するか、6 IDに合う配布プロファイルを指定する。再生成した場合はチームとURLを再適用する。 [Xcodeの配布手順](https://developer.apple.com/documentation/xcode/distributing-your-app-for-beta-testing-and-releases)
3. 実機向けにReleaseをアーカイブし、Xcode Organizerでアプリを検証する。全6バンドルのバージョン・ビルド番号・署名・`PrivacyInfo.xcprivacy` と、プライバシーレポートを確認する。既に同じ版のビルド1がアップロード済みなら `CURRENT_PROJECT_VERSION` を上げる。
4. TestFlightまたは配布相当の実機で、起動、[審査メモのシールド操作](app-store/review-notes.ja.md)、購入・復元と実価格、両方の画面からの公開規約リンクを確認する。年額の無料体験の有無を対象アカウント別に確認する。
5. [日本語掲載文](app-store/metadata.ja.json)と[プライバシー回答案](app-store/app-privacy.ja.md)を転記し、審査メモを添える。[掲載用キャプション](app-store/screenshots.ja.md)を対応する撮影画像に載せる。App Store ConnectではApple標準EULAを使用し、プライバシーポリシーURL欄に公開URLを入れる。掲載文の無料期間と最終的な商品設定を照合する。 [App Review 3.1.2](https://developer.apple.com/app-store/review/guidelines/#subscriptions)

## App Review 4.10の対応方針（決定済み）

選んだアプリのスクリーンタイム利用時間レポートを無料にする。Proは、アプリ独自の回数履歴・週比較と連続日数、複数の制限予定、待ち時間と制限画面のメッセージの変更に限る。提出用ビルドでは、未購入時とProの期間終了後に同じレポートを開けることを確認する。 [審査メモ](app-store/review-notes.ja.md)

> You may not monetize built-in capabilities provided by the hardware or operating system, such as Push Notifications, the camera, or the gyroscope; or Apple services and technologies, such as Apple Music access, iCloud storage, or Screen Time APIs.

[App Review Guidelines 4.10](https://developer.apple.com/app-store/review/guidelines/#monetizing-built-in-capabilities)
