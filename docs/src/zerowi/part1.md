# パート1: リソース

Raspberry Piボードに搭載されているWiFiチップはBroadcom BCM43xxxシリーズの
ものですがCypress社に引き継がれ、CYW43xxxと改名されました。Pi ZeroWは
CYW43438を使用しており、PDFデータシートは[ここ](https://www.infineon.com/dgdl/Infineon-YW43438_Single-Chip_IEEE_802_11_b_g_n_MAC_Baseband_Radio_with_Integrated_Bluetooth_5-DataSheet-v16_00-EN.pdf?fileId=8ac78c8c882315570188262f3ff11a8a)にあります。

新しいドライバを作成する際の明らかな出発点は既存のLinuxドライバです。
これは"Broadcom Full MAC" (BRCMFMAC) として知られています。ソースは
[ここ](https://github.com/torvalds/linux/tree/master/drivers/net/wireless/broadcom/brcm80211/brcmfmac)から入手できます。

より新しいドライバは[Cypress WICED Development system](https://www.cypress.com/products/wiced-software)に
含まれています。これはEclipseをベースにしており、非常に包括的で、幅広い
ワイヤレスチップと機能をカバーしています。

よりコンパクトなバージョンのコードはリアルタイムシステムへの統合を目的と
している[Cypress Wifi Host Driver](https://github.com/Infineon/wifi-host-driver), 
[API](https://infineon.github.io/wifi-host-driver/html/index.html)が利用できます。

もう1つ（非常に珍しい）WiFiドライバがPlan9オペレーティングシステムに
あり、1つのファイル[ether4330.c](https://9p.io/sources/contrib/miller/9/bcm/ether4330.c)に含まれています。このドライバは型破りなオペレーティング
システムに依存する部分が多く、ベアメタルプラットフォームで動作させるには
大幅な修正が必要ですが非常にコンパクトなコードを作成することに成功して
おり興味深いものです。

CYW43439を使ったSPIインタフェースの例としてはRaspberry Pi Pico W用の
[Zerowiスタンドアロンドライバ](https://iosoft.blog/picowi)をご覧に
なってください。

このように幅広いソースコードが利用できるのはすばらしいですが、実際には
このプロジェクトではほとんど使用していません。なぜなら、最も単純な
バージョンでさえ非常に複雑であり、隠れた依存関係やタイミングの問題が
あるからです。そのため、既存のコードを単純化するのではなく、すべての
コードを一から書き直しました。

Broadcom/Cypressチップに関するドキュメントは非常に限られており、データ
シートにはチップ内部に関する情報は最低限しか記載されていません。
プログラミングマニュアルはありますがCypress社との機密保持契約をしないと
入手できません。このブログで書くことが厳しく制限されるため、その文書に
アクセスしたことがありません。そのため、私は自由に入手できる情報とロジック
解析、そして数多くの試行錯誤だけを駆使して開発しました。

ロジックアナライザーに関してはこのプロジェクトの要件は少し厳しいもので
した。Raspberry Pi ZeroWは起動に1分近くかかるためハードウェア動作ログは
非常に長くなり、ほとんどのロジックアナライザのメモリをオーバーフローして
しまいます。そのため、PCのハードディスクに連続的にデータを送信できる
「ストリーミング」アナライザを使用する必要があります。私は
[DreamSourceLab](https://www.dreamsourcelab.com/)社のDSLogic Basicを
使用していますが、これは8ビット値を毎秒20メガサンプルでストリーミングでき、
Sigrokベースの使いやすいGUIを持っているからです。ただし、毎秒10メガ
サンプルでストリーミングするよりシンプルな装置でもほとんどの分析作業には
十分かもしれません。

[Sigrok pulseview](https://sigrok.org/)（オープンソースのロジック
アナライザGUI）にはセキュアデジタル（SD）デコーダが内蔵されていますが
Broadcom/CypressチップのSDIO (Secure Digital I/o) インタフェースでは
使用に限界があるため、解析には非常に大きなCSVファイル（5ギガバイト以上！）
としてデータをエクスポートし、C言語で書いた独自のソフトウェアツールを
使って解析しています。Pythonでは非常に遅いでしょう。

この解析コードを一部変更したコードを使ってこのブログで使うロジック
アナライザのダイアグラムを描いています。これらはすべて実行データから
取り出したものです。

データ解析ツールはWindows PC上で動作し[cygwin](https://www.cygwin.com/)
プロジェクトのgcc 7.4.0または8.2.0を使ってコンパイルしています。この
コードはLinuxでも最小限の修正で動作すると思われますが試している時間が
ありません。プログラムはコマンドラインで直接コンパイルすることもできます。
たとえば、`sd_decoder.exe`を作成するには次のようにコマンドを叩きます。

```bash
gcc -Wall -o sd_decoder sd_decoder.c
```

SDIOインタフェースを理解したいのであれば[SDアソシエーション](https://www.sdcard.org/downloads/pls/index.html)から
入手できる仕様書は必読です。

ソースコードは[https://github.com/jbentham/zerowi](https://github.com/jbentham/zerowi)にあります。

*Copyright (c) Jeremy P Bentham 2020.*
