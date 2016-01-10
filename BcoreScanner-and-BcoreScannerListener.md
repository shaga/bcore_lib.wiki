# BcoreScanner & BcoreScannerListener

アドバタイジング中のbCoreをスキャンするためのクラスです。

## 基本的な使い方

1. オブジェクトを生成する。
1. ``BcoreScanner.setOnBcoreScannerListener(BcoreScannerListener bcoreScannerListener)`` でイベントリスナを登録する。
1. ``BcoreScanner.startScan()`` を実行する。

