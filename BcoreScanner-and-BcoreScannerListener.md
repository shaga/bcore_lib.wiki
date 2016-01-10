# BcoreScanner & BcoreScannerListener

アドバタイジング中のbCoreをスキャンのために利用するクラス/インターフェースです。

## 基本的な使い方

1. ``BcoreScanner`` オブジェクトを生成する。
1. ``BcoreScanner.setOnBcoreScannerListener(BcoreScannerListener bcoreScannerListener)`` でイベントリスナを登録する。
1. ``BcoreScanner.startScan()`` を実行する。

## イベント

``BcoreScannerListener`` は2つのイベントをメソッドを定義します。

1. ``BcoreScannerListener.onFoundBcore(String name, String addr)``

    bCoreからのアドバタイジングパケットを受信すると実行されます。 
    ``name`` 引数はbCoreのデバイス名(「bCore_」の後にシリアルIDが付与されているようです)が、
    ``addr`` 引数はbCoreのBluetooth MACアドレスが渡されます。

    ただし、以下の点に注意してください。

    * bCoreはアドバタイジングパケットにプライマリサービスとして、bCoreサービスのUUIDを含んでおり、
        ``BcoreScanner`` はそのアドバタイジングパケットにbCoreサービスのUUIDを含むデバイスを発見した時のみこのメソッドを実行します。

    * スキャン実行中に同一のデバイスからのアドバタイジングパケットを複数回受信すると、その度にこのメソッドが呼ばれることになります。
        リストとして表示する際には、インターフェースを定義したアプリケーション側で対応してください。

1. ``BcoreScannerListener.onScanComplated()``

    スキャンを停止させた後に実行されます。

    ``BcoreScanner.startScan()`` を実行後、約10秒後に自動的にスキャンを停止しますが、それよりも早くにスキャンを停止させたい場合は、
    ``BcoreScanner.stopScan()`` を実行してください。自動的に停止された場合、明示的に提示させた場合、いずれの場合もこのメソッドは実行されます。