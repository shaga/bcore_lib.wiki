# BcoreValueUtil

bCoreのキャラクタリスティック値のためのクラスです。

## よく使われるだろうメソッド

1. ``BcoreValueUtil.convertMotorValue(int value, boolean isFlip)``

    モータPWMキャラクタリスティックに渡すための値を``value`` 引数を元に0から255に入るように値を変換します。
    また、 ``isFlip`` 引数が ``true`` の場合、値を反転 ``value = 255 - value`` とします。
    
    ```
int value;
value = BcoreValueUtil.convertMotorValue(10, false);   // value = 10
value = BcoreValueUtil.convertMotorValue(10, true);    // value = 245
value = BcoreValueUtil.convertMotorValue(-10, false);  // value = 0
value = BcoreValueUtil.convertMotorValue(-10, true);   // value = 255
value = BcoreValueUtil.convertMotorValue(260, false);  // value = 255
value = BcoreValueUtil.convertMotorValue(260, true);   // value = 0
    ```

1. ``BcoreValueUtil.convertServoValue(int value, boolean isFlip, int trim)``

    サーボ位置キャラクタリスティックに渡すための値を``value`` 引数を元に0から255に入るように値を変換します。
    また、 ``isFlip`` 引数が ``true`` の場合、値を反転 ``value = 255 - value`` とし、 
    ``trim`` 引数で中心位置からずらすことができます。

    ```
int value;
value = BcoreValueUtil.convertServoValue(10, false, 0);   // value = 10
value = BcoreValueUtil.convertServoValue(10, true, 0);    // value = 245
value = BcoreValueUtil.convertServoValue(10, false, 5);   // value = 15
value = BcoreValueUtil.covvertServoValue(10, true, 5);    // value = 255
value = BcoreValueUtil.convertServoValue(10, false, -20); // value = 0
value = BcoreValueUtil.convertServoValue(10, true, 20);   // value = 255
value = BcoreValueUtil.convertServoValue(-10, false, 0);  // value = 0
value = BcoreValueUtil.convertServoValue(-10, true, 0);   // value = 255
value = BcoreValueUtil.convertServoValue(260, false, 0);  // value = 255
value = BcoreValueUtil.convertServoValue(260, true, 0);   // value = 0
    ```

## bCore派生モジュールを想定したメソッド

以下のメソッドは、bCore派生モジュールを想定された有効チャンネルキャラクタリスティックの利用を想定しています。
bCoreのみをターゲットとするアプリケーションでは利用することは少ないと考えられます。

どのメソッドの ``value`` 引数は、有効チャンネルキャラクタリスティックの値を渡します。

### ``hasEnableXXX`` メソッド

各機能の有効なチャンネルがあるかを判定します。

1. ``BcoreValueUtil.hasEnableMotor(byte[] value)`` (モータ)
1. ``BcoreValueUtil.hasEnableServo(byte[] value)`` (サーボ)
1. ``BcoreValueUtil.hasEnablePortOut(byte[] value)`` (ポート出力)

### ``isEnableXXXIdx`` メソッド

各機能のチャンネルについて、 ``idx`` 引数(0～3)に相当するチャンネルが有効化どうかを取得します。

1. ``BcoreValueUtil.isEnabledMotorIdx(byte[] value, int idx)`` (モータ)
1. ``BcoreValueUtil.isEnabledServoIdx(byte[] value, int idx)`` (サーボ)
1. ``BcoreValueUtil.isEnabledPortOutIdx(byte[] value, int idx)`` (ポート出力)

