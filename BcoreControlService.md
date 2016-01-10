# BcoreControlService

bCoreとの接続管理、キャラクタリスティックの読み書きをするためのサービスを定義したクラスです。

## 基本的な使い方

### AndroidManifest.xmlに定義する。

アプリケーションからサービスを実行できるように以下の記述をAndroidManifest.xmlに追加してください。

```AndroidManifest.xml
<service android:name="net.shaga_workshop.bcore_lib.BcoreControlService"
    android:enabled="true" />
```

### アプリケーションからサービスをバインドする

``BcoreControlService`` は ｀｀Context.bindService`` を使い、バインドして利用してください。 ``Context.bindService`` に渡す ``ServiceConnection.onServiceConnected`` の ``IBinder service`` 引数は ``BcoreControlService.LocalBinder`` クラスで、
``BcoreControlService.LocalBinder.getService()`` で ``BcoreContorlService`` のオブジェクトを取得できます。

### bCoreに接続する

``BcoreContorlService.connect`` でサービスを通じて、bCoreとの接続を確立できます。次の2つのオーバーロードがあります。

1. ``BcoreControlService.connect(String addr)``

    ``addr`` 引数は、接続したいbCoreのBluetooth MACアドレスです。

1. ``BcoreControlService.connect(String addr, int spanReadBatteryMsec)``

    ``addr`` 引数は、接続したいbCoreのBluetooth MACアドレスです。

    ``spanReadBatteryMsec`` はバッテリー値キャラクタリスティックの読み込み間隔をミリ秒で指定します。
    0よりも大きな値渡すと、バッテリー値キャラクタリスティックの読み込み完了後、指定時間後に再度バッテリーキャラクタリスティックの値の読み込み要求をします。
    ``BcoreControlService.setTimerSpanReadBattery(int spanReadBatteryMsec)`` メソッドで変更することができます。

### bCoreのキャラクタリスティックの操作をする

1. ``BcoreControlService.readBatteryVoltage()``

    バッテリー値キャラクタリスティックに読み込み要求をします。

1. ``BcoreControlService.readFunctions()``

    有効チャンネルキャラクタリスティックに読み込みを要求します。

1. ``BcoreContorlService.writeMotorPwm(byte idx, byte pwm)``

    モータPWMキャラクタリスティックに対して、``idx`` 引数のチャンネルに対して、 ``pwm`` の値を設定するような書き込みを供給します。

1. ``BcoreControlService.writeServoPos(byte idx, byte pos)``

    サーボ位置キャラクタリスティックに対して、 ``idx`` 引数のチャンネルに対して、 ``pos`` の値を設定するような書き込みを供給します。

1. ``BcoreControlService.writePortOut(byte data)``

   ポート出力キャラクタリスティックに対して、 ``data`` 引数の値の書き込み要求をします。 
   ``data`` 引数は、nビット目がチャンネルnの出力状態を指します。bCoreでは、ポート出力はチャンネル0しかないので、0x01でポート出力ON、0x00でポート出力OFFとなります。

### bCoreとの接続を切断する。

``BcoreContorlService.disconnect` で接続中のbCoreとの接続を切断する。

