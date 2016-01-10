# bcore_libの使い方

## アプリケーションに取り込むには
Android Studioプロジェクトのアプリケーションbuild.gradleに以下の内容を追加してください。

```build.gradle
repositories {
	maventCentral()
	maven {
		url 'http://shaga.github.com/bcore_lib/repository'
	}
}

dependencies {
	compile 'net.shaga_workshop:bcore_lib:0.1.0@aar'
}
```

## クラスについて

* BcoreUuid
* [BcoreConsts](BcoreConstsクラス)
* BcoreValueUtil
* BcoreScanner
* BcoreScannerListener
* BcoreInfoReceiver
* BcoreInfoUpdateListener
* BcoreControlService
