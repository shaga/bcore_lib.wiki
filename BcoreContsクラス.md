# BcoreConstsクラス

bCoreを利用するための定数を定義したクラスです。bcore_libを利用するアプリケーションからは主に次の4つの定数が使われます。

1. ``BcoreConsts.MOTOR_STOP_VALUE``

    モータを停止させるための値 ``0x80`` です。

1. ``BcoreConsts.SERVO_CENTER_POS``

    サーボの中央位置となる値 ``0x80`` です。

1. ``BcoreConsts.MOTOR_SERVO_MIN``

    モータ、サーボへ渡す最小値 ``0x00`` です。

1. ``BcoreConsts.MOTOR_SERVO_MAX``

    モータ、サーボへ渡す最大値 ``0xFF`` です。
