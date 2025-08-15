# Zerowi: Raspberry Pi用のベアメタルのWiFiドライバ

[Lean2: Embedded systes without the bloat](https://iosoft.blog/zerowi/)

Raspberry PiでLinuxを実行することには多くの利点があるが、生のスピードは
その1つではありませｎ。オペレーティングシステム（OS）が介入し続けると、
高いデータスループットを達成することが難しくなるからです。そのため、
要求の厳しいアプリケーションでは、OSなしの「ベアメタル」モードで実行する
のが望ましい場合があります。

すべての機能をゼロからプログラムする必要があるため、これは容易ではありません。
Web上にはコンソールI/OやUSBサポートを提供する様々なプロジェクトがありますが
ベアメタルのWiFiドライバは見つけることはできませんでした。このプロジェクトは
Raspberry Piや同様のボードやモジュールにあるWiFiチップを駆動するためのゼロから
書きあげたCコードを提供してその欠落を埋めるものです。開発プロセスは複雑なので
プロジェクトをいくつかの部分に分けました。

- [パート1: リソース](part1.md) プロジェクトで使用するハードウェアと
    ソフトウェアのリソース
- [パート2: SDIO](part2.md) CPUとワイヤレスチップ間のSDIOインタフェースの説明
- [パート3: 初期化](part3.md) チップ内のサブシステとその初期化方法
- [パート4: ファームウェアのロード](part4.md) CypressファームウェアをWiFi CPUに
    ロードして実行
- [パート5: IOCTL](part5.md) サブシステムの制御と構成、ワイヤレスネットワークの
    スキャン
- [パート6: ネットワーキング](part6.md) WPAまたはWPA2セキュリリティを使った
    ネットワーク接続

[GitHub上のソースコード](https://github.com/jbentham/zerowi)

**Bluetooth**: ワイヤレスチップにはBluetooshの機能もありますがこのプロジェクトでは
WiFiだけにフォーカスします。

Raspberry Pi Pico W上のCUW43439チップ用のドライバも作成しています。これは
SPIインタフェースを使用しています。[PicoWi](https://iosoft.blog/picowi)を
参照してください。

*Copyright (c) Jeremy P Bentham 2020*
