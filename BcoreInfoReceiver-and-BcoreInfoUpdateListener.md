# BcoreInfoReceiverとBcoreInfoUpdateListener

[BcoreControlService](BcoreControlService) からbCoreの接続状態、サービスの発見、キャラクタリスティック値の読込結果といった通知を受け取るためのクラス/インターフェースです。

## 基本的な使い方

1. ``BcoreInfoReceiver`` オブジェクトを生成する。
1. ``BcoreInfoReceiver.setBcoreInfoUpdateListener(BcoreInfoUpdateListener listener)`` でイベントリスナを登録する。
1. サービスからの通知を受けたい ``Activity`` などで ``Context.registerReceiver`` メソッドなどで ``BcoreInfoReceiver`` を登録する。
1. 不要になったら ``Context.unregisterReceiver`` で ``BcoreInfoReceiver`` を削除する。

## ``BcoreInfoReceiver`` の登録

登録のための ``IntentFilter`` は ``BcoreInfoReceiver.createIntentFilter()`` で生成できます。

## イベント

``BcoreInfoUpdateListener`` は4つのメソッドを定義します。

1. ``BcoreInfoUpdateListener.onConnectionChanged(int state)``

    bCoreとの接続状態が変更されると実行されます。 ``state`` 引数は以下の4つの状態を指します。

    * ``BcoreContorlService.BCORE_CONNECTION_STATE_DISCONNECTED`` (=0/切断完了)
    * ``BcoreControlService.BCORE_CONNECTION_STATE_CONNECTIONG`` (=1/接続中)
    * ``BcoreControlService.BCORE_CONNECTION_STATE_CONNECTED`` (=2/接続完了)
    * ``BcoreControlService.BCORE_CONNECTION_STATE_DISCONNECTing`` (=3/切断中)

1. ``BcoreInfoUpdateListener.onDiscoveredService(boolen isDiscovered)``

    bCoreに含まれるサービス検索が完了すると実行されます。 
    ``isDiscovered`` 引数は、サービス検索の結果、bCoreサービスが含まれている場合は ``true`` 、含まれていない場合は ``false`` となります。

1. ``BcoreInfoUpdateListener.onReadBatteryVoltage(int vol)``

    bCoreのバッテリ電圧キャラクタリスティック値の読み込みが完了すると実行されます。 ``vol`` 引数はmV単位での電圧値となります。

1. ``BcoreInfoUpdateListener.onReadFunctions(byte[] value)``

    bCoreの有効チャンネルキャラクタリスティック値の読み込みが完了すると実行されます。 ``value`` 引数はキャラクタリスティックの値です。
