失敗 a07dd2b7ce539d34d9944a9edcdcd3a6ab4c87e0

- 実行URL: https://github.com/YutoNishimura-v2/screen-pause/actions/runs/46639024268
- 失敗したステップ: iPhone シミュレータで撮影
- コミット: a07dd2b7ce539d34d9944a9edcdcd3a6ab4c87e0

## エラー行

```text
[02-screenshots.txt:3501] /Users/runner/work/screen-pause/screen-pause/ScreenshotTests/ScreenshotTests.swift:157: error: -[ScreenshotTests.ScreenshotTests testFirstBlockRequiresFreshConsentAfterMinuteChanges] : XCTAssertTrue failed
[02-screenshots.txt:4966] ** TEST FAILED **
```

## ステップ別ログ（末尾150行）

### 01-xcodegen（全10行中 末尾10行）

全文: [01-xcodegen.txt](01-xcodegen.txt)

```text
[32m==>[0m [1mDownloading bottle manifests[0m
✔︎ Bottle Manifest xcodegen (2.48.0)
[32m==>[0m [1mFetching downloads for: [32mxcodegen[39m[0m
✔︎ Bottle xcodegen (2.48.0)
[34m==>[0m [1mPouring xcodegen--2.48.0.arm64_tahoe.bottle.tar.gz[0m
🍺  /opt/homebrew/Cellar/xcodegen/2.48.0: 38 files, 9.8MB
⚙️  Generating plists...
⚙️  Generating project...
⚙️  Writing project...
Created project at /Users/runner/work/screen-pause/screen-pause/ScreenPause.xcodeproj
```

### 02-screenshots（全4968行中 末尾150行）

全文: [02-screenshots.txt](02-screenshots.txt)

```text
    t =    12.52s     Wait for jp.screenpause.app to idle
    t =    12.52s     Find the "home-paywall" Button
    t =    12.56s     Check for interrupting elements affecting "home-paywall" Button
    t =    12.60s     Synthesize event
    t =    12.90s     Wait for jp.screenpause.app to idle
    t =    13.62s Waiting 8.0s for "ひと呼吸 Pro" NavigationBar to exist
    t =    14.67s     Checking `Expect predicate `existsNoRetry == 1` for object "ひと呼吸 Pro" NavigationBar`
    t =    14.67s         Checking existence of `"ひと呼吸 Pro" NavigationBar`
    t =    14.75s Waiting 8.0s for "paywall-form" CollectionView to exist
    t =    15.76s     Checking `Expect predicate `existsNoRetry == 1` for object "paywall-form" CollectionView`
    t =    15.76s         Checking existence of `"paywall-form" CollectionView`
    t =    15.83s Checking existence of `"paywall-form" CollectionView`
    t =    15.89s Find the "paywall-form" CollectionView
    t =    15.95s Find the Target Application 'jp.screenpause.app'
    t =    16.00s Find the "ひと呼吸 Pro" NavigationBar
    t =    16.07s Checking existence of `"paywall-restore" Button`
    t =    16.13s Find the "paywall-restore" Button
    t =    16.20s Press "paywall-form" CollectionView[0.50, 0.80] for 0.1 seconds, then drag to "paywall-form" CollectionView[0.50, 0.80] -> (0.0, -20.3) with velocity of 250.00 pixels per second, and then hold for 0.2 seconds 
    t =    16.20s     Wait for jp.screenpause.app to idle
    t =    16.20s     Find the "paywall-form" CollectionView
    t =    16.26s     Check for interrupting elements affecting "paywall-form" CollectionView
    t =    16.32s     Synthesize event
    t =    16.33s         Find the "paywall-form" CollectionView
    t =    16.40s         Find the "paywall-form" CollectionView
    t =    16.49s         Find the "paywall-form" CollectionView
    t =    16.56s         Find the "paywall-form" CollectionView
    t =    16.63s         Find the "paywall-form" CollectionView
    t =    17.34s     Wait for jp.screenpause.app to idle
    t =    17.35s Checking existence of `"paywall-restore" Button`
    t =    17.42s Find the "paywall-restore" Button
    t =    17.49s Find the "paywall-restore" Button
    t =    17.58s Find the "paywall-restore" Button
    t =    17.64s Tap "paywall-restore" Button
    t =    17.64s     Wait for jp.screenpause.app to idle
    t =    17.65s     Find the "paywall-restore" Button
    t =    17.72s     Check for interrupting elements affecting "paywall-restore" Button
    t =    17.79s     Synthesize event
    t =    18.09s     Wait for jp.screenpause.app to idle
    t =    18.35s Checking existence of `"paywall-form" CollectionView`
    t =    18.42s Find the "paywall-form" CollectionView
    t =    18.49s Find the Target Application 'jp.screenpause.app'
    t =    18.54s Find the "ひと呼吸 Pro" NavigationBar
    t =    18.62s Checking existence of `"paywall-restore-message" StaticText`
    t =    18.69s Find the "paywall-restore-message" StaticText
    t =    18.77s Press "paywall-form" CollectionView[0.50, 0.80] for 0.1 seconds, then drag to "paywall-form" CollectionView[0.50, 0.80] -> (0.0, -62.3) with velocity of 250.00 pixels per second, and then hold for 0.2 seconds 
    t =    18.77s     Wait for jp.screenpause.app to idle
    t =    18.78s     Find the "paywall-form" CollectionView
    t =    18.85s     Check for interrupting elements affecting "paywall-form" CollectionView
    t =    18.92s     Synthesize event
    t =    18.93s         Find the "paywall-form" CollectionView
    t =    19.00s         Find the "paywall-form" CollectionView
    t =    19.08s         Find the "paywall-form" CollectionView
    t =    19.16s         Find the "paywall-form" CollectionView
    t =    19.24s         Find the "paywall-form" CollectionView
    t =    20.10s     Wait for jp.screenpause.app to idle
    t =    20.42s Checking existence of `"paywall-restore-message" StaticText`
    t =    20.51s Find the "paywall-restore-message" StaticText
    t =    20.61s Find the "paywall-restore-message" StaticText
    t =    20.70s Find the "paywall-restore-message" StaticText
    t =    20.77s Checking existence of `"paywall-form" CollectionView`
    t =    20.83s Find the "paywall-form" CollectionView
    t =    20.90s Find the Target Application 'jp.screenpause.app'
    t =    20.96s Find the "ひと呼吸 Pro" NavigationBar
    t =    21.02s Checking existence of `"paywall-monthly" Button`
    t =    21.10s Find the "paywall-monthly" Button
    t =    21.18s Find the "paywall-monthly" Button
    t =    21.27s Tap "paywall-monthly" Button
    t =    21.27s     Wait for jp.screenpause.app to idle
    t =    21.28s     Find the "paywall-monthly" Button
    t =    21.36s     Check for interrupting elements affecting "paywall-monthly" Button
    t =    21.43s     Synthesize event
    t =    21.72s     Wait for jp.screenpause.app to idle
    t =    21.73s Checking existence of `"paywall-form" CollectionView`
    t =    21.80s Find the "paywall-form" CollectionView
    t =    21.87s Find the Target Application 'jp.screenpause.app'
    t =    21.93s Find the "ひと呼吸 Pro" NavigationBar
    t =    22.00s Checking existence of `"paywall-purchase" Button`
    t =    22.07s Find the "paywall-purchase" Button
    t =    22.16s Find the "paywall-purchase" Button
    t =    22.24s Tap "paywall-purchase" Button
    t =    22.24s     Wait for jp.screenpause.app to idle
    t =    22.25s     Find the "paywall-purchase" Button
    t =    22.31s     Check for interrupting elements affecting "paywall-purchase" Button
    t =    22.38s     Synthesize event
    t =    22.68s     Wait for jp.screenpause.app to idle
    t =    22.68s Checking existence of `"paywall-form" CollectionView`
    t =    22.75s Find the "paywall-form" CollectionView
    t =    22.82s Find the Target Application 'jp.screenpause.app'
    t =    22.88s Find the "ひと呼吸 Pro" NavigationBar
    t =    22.96s Checking existence of `"paywall-message" StaticText`
    t =    23.02s Find the "paywall-message" StaticText
    t =    23.10s Find the "paywall-message" StaticText
    t =    23.18s Find the "paywall-message" StaticText
    t =    23.25s Checking existence of `"paywall-form" CollectionView`
    t =    23.32s Find the "paywall-form" CollectionView
    t =    23.39s Find the Target Application 'jp.screenpause.app'
    t =    23.45s Find the "ひと呼吸 Pro" NavigationBar
    t =    23.52s Checking existence of `"利用規約" Any`
    t =    24.03s Find the "利用規約" Any
    t =    24.53s Press "paywall-form" CollectionView[0.50, 0.80] for 0.1 seconds, then drag to "paywall-form" CollectionView[0.50, 0.80] -> (0.0, -62.3) with velocity of 250.00 pixels per second, and then hold for 0.2 seconds 
    t =    24.53s     Wait for jp.screenpause.app to idle
    t =    24.57s     Find the "paywall-form" CollectionView
    t =    24.65s     Check for interrupting elements affecting "paywall-form" CollectionView
    t =    24.72s     Synthesize event
    t =    24.73s         Find the "paywall-form" CollectionView
    t =    24.80s         Find the "paywall-form" CollectionView
    t =    24.87s         Find the "paywall-form" CollectionView
    t =    24.94s         Find the "paywall-form" CollectionView
    t =    25.02s         Find the "paywall-form" CollectionView
    t =    25.87s     Wait for jp.screenpause.app to idle
    t =    25.88s Checking existence of `"利用規約" Button`
    t =    26.39s Find the "利用規約" Button
    t =    26.98s Find the "利用規約" Button
    t =    27.57s Checking existence of `"paywall-restore-message" StaticText`
    t =    27.65s Tear Down
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallDemoRestoreThenPlanChangeThenPurchase]' passed (27.896 seconds).
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallRejectsPartialTermsInFormViewport]' started.
    t =     0.00s Start Test at 2026-12-01 11:53:53.530
    t =     0.02s Set Up
    t =     0.03s Tear Down
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallRejectsPartialTermsInFormViewport]' passed (0.096 seconds).
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallRevealsOversizedBillingDetailsFromBeginningToEnd]' started.
    t =     0.00s Start Test at 2026-12-01 11:53:53.627
    t =     0.04s Set Up
    t =     0.04s Tear Down
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallRevealsOversizedBillingDetailsFromBeginningToEnd]' passed (0.096 seconds).
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallScrollsForCaptureEvenWhenPurchaseFitsInitially]' started.
    t =     0.00s Start Test at 2026-12-01 11:53:53.723
    t =     0.03s Set Up
    t =     0.03s Tear Down
Test Case '-[ScreenshotTests.ScreenshotTests testPaywallScrollsForCaptureEvenWhenPurchaseFitsInitially]' passed (0.087 seconds).
Test Suite 'ScreenshotTests' failed at 2026-12-01 11:53:53.810.
	 Executed 15 tests, with 1 failure (0 unexpected) in 530.841 (530.850) seconds
Test Suite 'ScreenshotTests.xctest' failed at 2026-12-01 11:53:53.810.
	 Executed 15 tests, with 1 failure (0 unexpected) in 530.841 (530.851) seconds
Test Suite 'All tests' failed at 2026-12-01 11:53:53.811.
	 Executed 15 tests, with 1 failure (0 unexpected) in 530.841 (530.852) seconds
2026-12-01 11:54:10.478 xcodebuild[2473:12329] [MT] IDETestOperationsObserverDebug: 565.083 elapsed -- Testing started completed.
2026-12-01 11:54:10.478 xcodebuild[2473:12329] [MT] IDETestOperationsObserverDebug: 0.000 sec, +0.000 sec -- start
2026-12-01 11:54:10.478 xcodebuild[2473:12329] [MT] IDETestOperationsObserverDebug: 565.083 sec, +565.083 sec -- end

Test session results, code coverage, and logs:
	/Users/runner/work/_temp/screenshots.xcresult

Failing tests:
	ScreenshotTests.testFirstBlockRequiresFreshConsentAfterMinuteChanges()

** TEST FAILED **

Testing started
```
