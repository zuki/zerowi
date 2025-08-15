# パート5: IOCTL

長い道のりでしたが、ついにWiFiチップでなにか有用なことを実現する段階に
近づいてきました。あとはIOCTLの問題を解決するだけです。

IOCTLはシリアルリンクやネットワークハードウェアの構成で既におなじみでしょう。
IOCTLはベンダ固有のドライバへのプログラミングインタフェースを提供します。
BCM/CTW43xxxチップはインテリジェントなチップ（独自のCPUを搭載しています）
なのでIOCTL呼び出しはチップにプログラムしたファームウェアによって直接処理
されます。したがって、オペレーティングシステムのない「ベアメタル」モードで
あってもIOCTLを処理する必要があります。

IOCTL呼び出しは、WICEDまたはWiFiホストドライバのwwd_wlioctl.h、またはwlioctl_defs.hにリストされており、300種類以上存在します。このポストでは
IOCTLリクエストを送信し、応答を処理するコードに焦点を当て、簡単なネット
ワークスキャンを実施して動作を確認します。送信と受信などのより興味深い
機能は次のパートまでお待ちください。

## メッセージ構造体

IOCTL呼び出しを使用する際には、基本的にWiFi RAMにデータパケットを書き込み、
応答を待ち、その後応答を読み戻します。想像されたようにリクエストと応答には
特定のデータ形式が定められていますがいくつかの不思議な特徴があります。

```c
#define IOCTL_MAX_DLEN  256
 
typedef struct {
    uint8_t  seq,       // sdpcm_sw_header
             chan,
             nextlen,
             hdrlen,
             flow,
             credit,
             reserved[2];
    uint32_t cmd;       // CDC header
    uint16_t outlen,
             inlen;
    uint32_t flags,
             status;
    uint8_t data[IOCTL_MAX_DLEN];
} IOCTL_CMD;
 
typedef struct {
    uint16_t len;
    uint8_t  reserved1,
             flags,
             reserved2[2],
             pad[2];
} IOCTL_GLOM_HDR;
```

IOCTLデータの最大の特徴は、常に16ビット長のワードで始まり、同じ長さの
ビット補数（最下位バイトが先頭）が続く点です。たとえば、変数 "bus:rxglom" に
1をセットするリクエストのデコードは以下のようになります。

```bash
19.290643 * Cmd 53 A500002C Wr WLAN 08000 len 44
19.290669 * Rsp 53 00001000 Flags 10
  Data  44 bytes: 2b 00 d4 ff 00 00 00 0c 00 00 00 00 07 01 00 00 0f 00 00 00 02 00 02 00 00 00 00 00 62 75 73 3a 72 78 67 6c 6f 6d 00 01 00 00 00 00 *
 IOC_W  44 bytes: seq=0 chan=0 nextlen=0 hdrlen=C flow=0 credit=0 cmd=107 outlen=F inlen=0 flags=20002 status=0 set 'bus:rxglom'
19.290769   Ack 2F FF
```

これがIOCTLメッセージであることは最初の2バイトと続く2バイトを足すことで
チェックできます。すなわち、002B + FFD4 = FFFF。ここではコマンド53を使用して
RAD機能に44バイトのリクエスト（実際には43バイトで、最も近い4バイト単位に
切り上げています）を送信しています。このリクエストにはほとんどがゼロの
ヘッダーに、変数を設定するためのIOCTL番号0x107（10進数では263）、ヌル終端
された変数名、そしてバイナリ値が続きます。

その後はWiFiチップをポーリングして応答が利用可能かどうかを確認し、利用
可能であれば応答を承認する必要があります。

```bash
19.291055 * Cmd 53 15404004 Rd BAK  180000:A020 len 4
  Data   4 bytes: 40 00 80 00 *
19.291081 * Rsp 53 00001000 Flags 10
19.291179 * Cmd 53 95404004 Wr BAK  180000:A020 len 4
19.291205 * Rsp 53 00001000 Flags 10
  Data   4 bytes: 40 00 00 00 *
19.291259   Ack 28 3F
```

バックプレーンレジスタ2020（32ビット値ではA020）の値0x40は応答があることを
示しています。この応答はそのレジスタに0x40を書き込むことで確認され、その後、
応答が読み取られます。

```bash
19.291377 * Cmd 53 21000040 Rd WLAN 08000 len 64
19.291403 * Rsp 53 00001000 Flags 10
  Data  64 bytes: 2b 00 d4 ff 02 00 00 0c 00 11 00 00 07 01 00 00 0f 00 00 00 00 00 02 00 00 00 00 00 62 75 73 3a 72 78 67 6c 6f 6d 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 *
 IOC_R  64 bytes: seq=2 chan=0 nextlen=0 hdrlen=C flow=0 credit=11 cmd=107 outlen=F inlen=0 flags=20000 status=0 set 'bus:rxglom'
 ```

応答はリクエストと同じ長さであり、変数に書き込む際にはその大部分はコマンドの
コピーです。応答を受信する際はリクエストと一致していることを確認することが
重要です。両者の同期は簡単にずれる可能性があるからです。残念ながらシーケンス
番号はこの目的には使用できません（この例では応答は2で、リクエストは0です）。
その代わり、"flags"の最上位の16ビットは"リクエストID"であるのでリクエストと
応答で一致するはずです。一方、下位16ビットは書き込みサイクルでは2、読み取り
では0に設定されています。

同様に奇妙なのはコマンドの長さが常にレスポンスと同じである点です。
たとえば、"ver"のような長いレスポンスを持つ短いコマンドの場合、たった
3文字の名前を伝えるためにコマンドの長さは296バイトになっています。これは
ちょっと異常です。いつか、ヘッダーフィールドを実験してこの問題を回避する
方法がないか確認したいと思います。

## Glom

WiFiドライバで初めて目にするまでこの単語は私の語彙にはありませんでしたし、
今でもその意味を完全には理解できていません。上記のトランザクションでは
"rxglom"に1をセットすることで受信コマンドを"glom"モードにしています
（"rx"はWiFiチップのコマンド受信を指し、ホスト側の受信ではありません）。

これをセットした後、WiFiチップに送信されるコマンドに別のヘッダーが追加
されます。私はもう一つ別の構造体と両構造体をカバーする共用体を使用して
対応しています。

```c
typedef struct {
    uint16_t len;
    uint8_t  reserved1,
             flags,
             reserved2[2],
             pad[2];
} IOCTL_GLOM_HDR;
 
typedef struct {
    IOCTL_GLOM_HDR glom_hdr;
    IOCTL_CMD  cmd;
} IOCTL_GLOM_CMD;
 
typedef struct
{
    uint16_t len,           // sdpcm_header.frametag
             notlen;
    union
    {
        IOCTL_CMD cmd;
        IOCTL_GLOM_CMD glom_cmd;
    };
} IOCTL_MSG;
```

良いニュースはすべてのメッセージの最初の4バイトは依然として常に同じである
ことです（16ビット長とそのビット補数）。悪いニュースは、新しいヘッダーが
その後ろに無理やり挿入され、他のヘッダーを8バイト分押し出していることです。

以下は、6バイトのMACアドレスである"cur_ethaddr"を取得する場合の例です。

```bash
19.291837 * Cmd 53 A5000038 Wr WLAN 08000 len 56
19.291863 * Rsp 53 00001000 Flags 10
  Data  56 bytes: 38 00 c7 ff 34 00 00 01 00 00 00 00 01 00 00 14 00 00 00 00 06 01 00 00 14 00 00 00 00 00 03 00 00 00 00 00 63 75 72 5f 65 74 68 65 72 61 64 64 72 00 00 00 00 00 00 00 *
 IOC_W  56 bytes: seq=1 chan=0 nextlen=0 hdrlen=14 flow=0 credit=0 cmd=106 outlen=14 inlen=0 flags=30000 status=0 get 'cur_etheraddr'
19.291973   Ack 2F FF
```

拡張ヘッダーには何か意味があるに違いないと思いますが今のところその内容は
まったく分かりません。Glomヘッダーにはそれが含まれていることを示す公式の
マーカーはないようなのでIOCTLをデコードしようとするソフトウェアにとって
困難な状況となっています。当面は、このオプションを有効または無効にするための
グローバル変数を使用することにし、無効のままにしています。その真の目的が
近いうちに明らかになることを願っています。

## 部分的なデータ読み取り

IOCTLコマンドの応答が長く、ソフトウェアですべてを読み取れない場合も、
残りのデータは次の読み取りで利用可能です。これは"ver"コマンドで確認できます。
このコマンドは296バイトの単一ブロックとして送信されますが、Linuxドライバは
まず、64バイトの1ブロックとして受け取り、次いで残りの224バイトを受け取って
います。

```bash
19.295186 * Cmd 53 A5000128 Wr WLAN 08000 len 296
19.295212 * Rsp 53 00001000 Flags 10
  Data 296 bytes: 28 01 d7 fe 24 01 00 01 00 00 00 00 03 00 00 14 00 00 00 00 06 01 00 00 04 01 00 00 00 00 05 00 00 00 00 00 76 65 72 00 76 65 72 00 00 ..and so on..
 IOC_W 296 bytes: seq=3 chan=0 nextlen=0 hdrlen=14 flow=0 credit=0 cmd=106 outlen=104 inlen=0 flags=50000 status=0 get 'ver'
19.295583   Ack 2F FF
19.295980 * Cmd 52 00000A00 Rd BUS  00005
19.296006 * Rsp 52 00001002 Flags 10 data 02
19.296178 * Cmd 53 15404004 Rd BAK  180000:A020 len 4
  Data   4 bytes: 40 00 80 00 *
19.296204 * Rsp 53 00001000 Flags 10
19.296321 * Cmd 53 95404004 Wr BAK  180000:A020 len 4
19.296347 * Rsp 53 00001000 Flags 10
  Data   4 bytes: 40 00 00 00 *
19.296404   Ack 28 3F
19.296563 * Cmd 53 21000040 Rd WLAN 08000 len 64
19.296589 * Rsp 53 00001000 Flags 10
  Data  64 bytes: 20 01 df fe 05 00 00 0c 00 14 00 00 06 01 00 00 04 01 00 00 00 00 05 00 00 00 00 00 77 6c 30 3a 20 4f 63 74 20 32 33 20 32 30 31 37 20 30 33 3a 35 35 3a 35 33 20 76 65 72 73 69 6f 6e 20 37 2e *
 IOC_R  64 bytes: seq=5 chan=0 nextlen=0 hdrlen=C flow=0 credit=14 cmd=106 outlen=104 inlen=0 flags=50000 status=0 get 'wl0: Oct 23 2017 03:55:53 version 7.'
19.296841 * Cmd 53 210000E0 Rd WLAN 08000 len 224
19.296867 * Rsp 53 00001000 Flags 10
  Data 224 bytes: 34 35 2e 39 38 2e 33 38 20 28 72 36 37 34 34 34 32 20 43 59 29 20 46 57 49 44 20 30 31 2d 65 35 38 64 32 31 39 66 0a 00 00 ..and so on..
```

これはすべての応答からすべてのデータを必ず読み取ることとリクエストIDが応答の
IDと一致していることを確認することの重要性を強調するものです。ネットワーク
ドライバが追跡を誤ることは容易に起こり得るからです。

## イベント

これまではリクエストとレスポンスの間で厳格な1対1のマッピングがある場合を
扱ってきました。しかし、余分なデータが利用可能であることをWi-Fiチップは
どのように示すのでしょうか。たとえば、1回のネットワークスキャンで10や20の
データブロック（各アクセスポイントごとに1つずつ）が生成される場合、これらの
データが利用可能であることをホストはどのように判断するのでしょうか。
割り込みピン（これは今後のブログで取り上げる予定）も考えられますが、ドライバ
ソフトウェアはデータが待機中であることどのようにを確認するのでしょうか。

私はこの点についてしばらく考え、これを示す特別なレジスタが存在するに違いないと
仮定していましたが、結局のところ、ドライバは通常のデータ読み取りを実行している
だけのようです。データが利用可能であれば、長さヘッダーで認識でき、そうで
なければゼロが返されます。

WiFiチップにはこのようなイベントをキューに格納するためのバッファ領域があります。
これはIOCTLヘッダーの"credit"値です。おそらくネットワークドライバはバッファ
不足でイベントが失われていないか確認するためにこの値をチェックすべきでしょう。

## ネットワークスキャン

ようやく何か役に立つことをできるようになりました。Wi-Fiネットワークのスキャン
です。2つのタイプのスキャン: "iscan"と"escan"があります。前者は増分スキャンで
あり使いやすそうですが一部のソースコードでは"deprecated"（非推奨）とマーク
されています。後者はより汎用性が高い（つまりより複雑）ようですが、推奨の
オプションのためこちらを使用します。

スキャンパラメータを構造体に設定する必要があります。周辺には多くのネットワークが
存在するため、通常、1つのチャンネルだけスキャンします。

```c
// WiFi channel number to scan (0 for all channels)
#define SCAN_CHAN       1
 
typedef struct {
    uint32_t version;
    uint16_t action,
             sync_id;
    uint32_t ssidlen;
    uint8_t  ssid[32],
             bssid[6],
             bss_type,
             scan_type;
    uint32_t nprobes,
             active_time,
             passive_time,
             home_time;
    uint16_t nchans,
             nssids;
    uint8_t  chans[14][2],
             ssids[1][32];
} SCAN_PARAMS;
 
SCAN_PARAMS scan_params = {
    .version=1, .action=1, .sync_id=0x1234, .ssidlen=0, .ssid={0}, 
    .bssid={0xff,0xff,0xff,0xff,0xff,0xff}, .bss_type=2, .scan_type=1, 
    .nprobes=~0, .active_time=~0, .passive_time=~0, .home_time=~0, 
#if SCAN_CHAN == 0
    .nchans=14, .nssids=0, 
    .chans={{1,0x2b},{2,0x2b},{3,0x2b},{4,0x2b},{5,0x2b},{6,0x2b},{7,0x2b},
      {8,0x2b},{9,0x2b},{10,0x2b},{11,0x2b},{12,0x2b},{13,0x2b},{14,0x2b}},
#else
    .nchans=1, .nssids=0, .chans={{SCAN_CHAN,0x2b}}, .ssids={{0}}
#endif
};
```

スキャンはこのデータを"escan" IOCTL呼び出しで送信することでトリガーされますが、
まず、レスポンスイベントに興味があることをチップに通知する必要があります。
これは受信したい各イベントに対応するビットをセットした非常に大きなビット
フィールドを送信することで行われます。対象のイベントは140種類以上あるため、
適切なものを選択する必要があります。このリストはCypress WiFi Host Driver
プロジェクトの一部である`whd_events_int.h`から取得しました。このプロジェクトが
何か分からない場合はこのブログの[パート1](part1.md)を参照してください。
そこには私が使用したすべてのリソースが説明されています。

それで、スキャンをトリガーするコードは次のようになります。

```C
#define EVENT_ESCAN_RESULT  69
#define EVENT_MAX           160
#define SET_EVENT(e)        event_msgs[e/8] = 1 << (e & 7)
uint8_t event_msgs[EVENT_MAX / 8];
 
SET_EVENT(EVENT_ESCAN_RESULT);
ioctl_set_data("event_msgs", event_msgs, sizeof(event_msgs));
ioctl_set_data("escan", &scan_params, sizeof(scan_params));
```

驚くほど簡単ですがスキャン結果が返ってくるまでです。このスキャン結果には
検出された各Wi-Fiアクセスポイントごとに1つの可変長レコードが含まれています。
データ量は非常に多く、1レコードあたり約300～600バイトあるため、大規模な
デコード処理が必要となります。

## スキャンデータのデコード

これまでのところ、プロジェクトには標準的なCypress/Broadcomヘッダーファイルを
includeするのを避けてきました。なぜなら、通常、どのヘッダーファイルも別の2つの
ヘッダーに依存し、それらのヘッダーはさらに別の5つのヘッダーに依存するなど、
依存関係が急速に拡大するためです。結果として、まったく必要のないOSの大きな
部分を包含することになり、デコードプロセスが非常に追いにくいものになります。

このプロジェクトにとって幸いなことに、これらの主要なOS依存関係を回避する方法が
あります。組み込みシステム用に作成されたヘッダーファイルを使用するのです。
具体的にはこのブログの[パート1](part1.md)で説明したCypress WiFiホストドライバ
です。スキャン応答データをデコードするために必要な構造体とそれらが定義されている
ファイルは次の通りです。

```bash
whd_types.h:
    whd_security, whd_scan_type, whd_bss_type, whd_802_11_band, whd_mac, whd_ssid, whd_bss_type, 
    whd_event_header [-> whd_event_msg], wl_bss_info
whd_events.h:
    whd_event_ether_header, whd_event_eth_hdr, whd_event_msg, whd_event
whd_wlioctl.h:
    wl_escan_result
```

これらのファイルの依存関係は次のファイルにあります。

```bash
cy_result.h, cyhal_hw_types.h, whd.h
```

このように、この段階では追加で6つのファイルを含めるだけで済み、オペレーティング
システムインタフェースの不要な複雑性を回避できました。結局のところ、この
ドライバはベアメタルコードであるべきだからです。

MACアドレス、チャネル番号、SSID（ネットワーク名）を表示するコードは次の
とおりです。

```c
// Escan result event (excluding 12-byte IOCTL header)
typedef struct {
    uint8_t pad[10];
    whd_event_t event;
    wl_escan_result_t escan;
} escan_result;
 
escan_result *erp = (escan_result *)eventbuff;
 
n = ioctl_get_event(eventbuff, sizeof(eventbuff));
if (n > sizeof(escan_result))
{
    printf("%u bytes\n", n);
    disp_mac_addr((uint8_t *)&erp->event.whd_event.addr);
    printf(" %2u ", SWAP16(erp->escan.bss_info->chanspec));
    disp_ssid(&erp->escan.bss_info->SSID_len);
}
```

スキャン結果のデータフィールドはネットワーク標準のバイト順
（ビッグエンディアン）のため、チャンネル番号はバイトスワップする必要が
あります。

## コードの実行

このコードを試すにはUSB-シリアルケーブルを接続したPi ZeroWとarm-none-eabi-gcc
コンパイラ、gdbデバッガが必要です。詳細な手順と簡単なテストプログラムは
[ここ](https://iosoft.blog/raspberry-pi-bare-metal-alpha/)にあります。
Zerowiプロジェクトを試す前にこのテストプログラムを実行することを勧めます。

ソースコードは[https://github.com/jbentham/zerowi](https://github.com/jbentham/zerowi)に
あります。Windowsでは"make_scan.bat"を実行するとzerowi.elfが生成され、
"run"バッチファイルを使用するとこのファイルをターゲットにダウンロードされます。
このスクリプトは"alpha_speedup.py"を実行し、シリアルリンクの速度を115200ボー
から921600ボーに加速し、run.gdbにあるセットアップコマンドを使用してArm gdbを
実行します。

Linux用のスクリプト"make_scan"と"run"も提供しています。これらのスクリプトは
"chmod +x"コマンドを使用して実行可能にする必要があります。Alpha デバッガは
arm-none-eabi-gdbを必要としますがこれは多くのLinuxディストリビューション
（Raspbian Buster を含む）には含まれていないのでソースからビルドする必要が
あるかもしれません。

私のWindowsシステムではシリアルポートCOM7を、Linuxでは/dev/ttyUSB0を使用して
います。あなたの環境では異なる可能性があるのでスクリプトを適切に修正する必要が
あります。Cypressファームウェアがビルドイメージに含まれている場合（すなわち、
"INCLUDE_FIRMWARE"が0でない場合）、ZeroWに実行可能イメージをロードするのに
10秒くらいかかります。コードを実行するとアクセスポイントのリストが表示される
はずです。エントリ数を少なくするため、デフォルトではチャンネル1の1つのチャネル
だけをスキャンするように設定しています。

```bash
360 bytes
7A:30:D9:96:DA:xx  1 BTWifi-X
460 bytes
84:A4:23:04:81:xx  1 PLUSNET
360 bytes
BC:30:D9:96:DA:xx  1 BTHub6
456 bytes
20:E5:2A:0E:A1:xx  1 Virginia Drive
312 bytes
7A:30:D9:96:DA:xx  1 BTWifi-with-FON
312 bytes
00:1D:AA:C1:75:xx  1 testnet
```

最後のアプセスポイントは次のブログ記事で使用する特別なテストネットワークです。

別のチャンネルを選択するにはzerowi.cの先頭にあるSCAN_CHANを変更してください。
0に設定するとすべてのチャンネルがスキャンされます。