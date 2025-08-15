# パート6: ネットワークに参加する

ここまで来るには長く複雑な旅を続けてきました。そのため、ネットワークに
参加するには、特にWPAセキュリティが関与する場合は、さらに多くの努力が
必要だと考えているかもしれません。

しかし、それは事実ではありません。なぜなら、私たちはインテリジェントな
ネットワークインタフェースを扱っているため、WPAの複雑な処理はチップ内の
ファームウェアによってすべて処理されるのでセキュアなネットワークに参加
するにはいくつかの簡単なIOCTLコマンドだけで済むからです。

このブログの目的上、既存のインフラストラクチャネットワークに、SSID (Service 
Set Identifier)が"testnet"で、WPAまたはWPA2パスワードが"testpass"のアクセス
ポイント (AP) が存在すると仮定します。これは純粋にテスト目的であり、必ず
変更する必要があります。

## OCTL呼び出し

IOCTLについては先のパートで詳細に説明しましたが、要約すると、ネットワーク
インタフェースの構成と監視に関するすべての側面をカバーする300種類を超える
呼び出しが存在します。一部の呼び出しの処理には相当な時間がかかるため、
ホストCPUはSDIOインタフェースをポーリングして応答をチェックする必要があります。

前パートではこの遅延に対応するため、一部の呼び出しに"while"ループを適用
しましたが、これがやや複雑になっていたため、IOCTL呼び出しにミリ秒単位の
再試行時間を追加しました。この値がゼロでない場合、この時間制限を超えるまで
コードは応答をポーリングし続けます。

この例として国の設定方法があります。

```c
if (!ioctl_set_data("country", 100, &country_struct, sizeof(country_struct)))
    printf("Can't set country\n");
```

コマンドを送信した後、コードは最大100ミリ秒間応答を待ち、その長さを返します。
エラーが発生した場合や応答がない場合は0を返します。

すべてのIOCTLのための標準のデータ形式がないため、コマンドとデータの不一致が
容易に発生します。各呼び出しにエラーを報告する診断関数を付けるのが理想的です。
これを行うため、エラーが発生した場合に関数名と最初の引数を報告するための
トークンペーストを持つIOCTL関数を実行する簡単なマクロを作成しました。
たとえば、事前共有キーを設定するコードは次のようになります。

```c
#define CHECK(f, a, ...) {if (!f(a, __VA_ARGS__)) \
                          printf("Error: %s(%s ...)\n", #f, #a);}
 
CHECK(ioctl_wr_data, WLC_SET_WSEC_PMK, 0, &wsec_pmk, sizeof(wsec_pmk));
```

すべてがOKの場合、これは次の呼び出しに等しくなります。

```c
ioctl_wr_data(WLC_SET_WSEC_PMK, 0, &wsec_pmk, sizeof(wsec_pmk));
```

データが正しくない場合、たとえば、キー文字列が短すぎる場合、実行時に
コンソールに次のエラーが報告されます。

```bash
Error: ioctl_wr_data(WLC_SET_WSEC_PMK ...)
```

このマクロはIOCTLプログラミングのエラーやタイミングの問題を特定するのに
非常に役立ちことがわかりました。

## インセキュアなネットワークに参加する

まず、セキュリティを無効にしたシンプルなテストネットワークから始めます。
言うまでもないことですが、このモードは重大なセキュリティリスクを伴うため、
細心の注意を払って使用する必要があります。

設定する必要があるのは2文字の国コードとSSID（ネットワーク名）だけで、
これらはIOCTL構造体を埋めるために使用されます。たとえば、次のようにします。

```c
#define SSID            "testnet"
#define COUNTRY         "GB"
#define COUNTRY_REV     -1
#define SECURITY        0  // Zero to disable security
wlc_ssid_t ssid={sizeof(SSID)-1, SSID};
wl_country_t country_struct = {.ccode=COUNTRY, .country_abbrev=COUNTRY, .rev=COUNTRY_REV};
```

国コードは使用可能なラジオチャンネルを定義します。一部の国ではチャンネル設定に
複数のバージョンが存在します。デフォルトのバージョンを使用するには`-1`の値を
指定します。

ネットワークに参加するには、まず、"インフラストラクチャ"モードを設定し、
各種のセキュリティ機能を無効にします。そして、ネットワークに参加するために
”SET_SSID" IOCTL コマンドを送信します。

```c
CHECK(ioctl_wr_int32, WLC_SET_INFRA, 50, 1);
CHECK(ioctl_wr_int32, WLC_SET_AUTH, 0, 0);
CHECK(ioctl_wr_int32, WLC_SET_WSEC, 0, SECURITY);
CHECK(ioctl_wr_int32, WLC_SET_WPA_AUTH, 0, 0);
ioctl_enable_evts(join_evts);
CHECK(ioctl_wr_data, WLC_SET_SSID, 100, &ssid, sizeof(ssid));
```

接続プロセスは数秒で完了し、成功または失敗が非同期イベントにより通知されます。
そのために"enable_evts"行が指定されています。これは、デバイスが接続中と接続
された際に受け取りたいイベントイベントを指定するものです。イベントメッセージの
詳細については以下で説明します。

## セキュアなネットワークに参加する

IOCTLコマンドは幅広いセキュリティオプションをカバーしています。広く使用されて
いるWPA-TKIPとWPA2-PSKをテストしました。

設定は複雑ではありません。難しい部分はチップのファームウェアが処理します。
コンパイル時定義を使用してセキュリティモードを選択しました。

```c
// Security settings: 0 for none, 1 for WPA_TKIP, 2 for WPA2
// The hard-coded password is for test purposes only!!!
#define SECURITY        2
#define PASSPHRASE      "testpass"
wsec_pmk_t wsec_pmk = {sizeof(PASSPHRASE)-1, WSEC_PASSPHRASE, PASSPHRASE};
 
#if SECURITY
CHECK(ioctl_wr_int32, WLC_SET_WSEC, 0, SECURITY==2 ? 6 : 2);
CHECK(ioctl_set_intx2, "bsscfg:sup_wpa", 0, 0, 1);
CHECK(ioctl_set_intx2, "bsscfg:sup_wpa2_eapver", 0, 0, -1);
CHECK(ioctl_set_intx2, "bsscfg:sup_wpa_tmo", 0, 0, 2500);
CHECK(ioctl_wr_data, WLC_SET_WSEC_PMK, 0, &wsec_pmk, sizeof(wsec_pmk));
CHECK(ioctl_wr_int32, WLC_SET_WPA_AUTH, 0, SECURITY==2 ? 0x80 : 4);
#endif
 
ioctl_enable_evts(join_evts);
CHECK(ioctl_wr_data, WLC_SET_SSID, 100, &ssid, sizeof(ssid));
```

一部のIOCTL呼び出しでは2つの32ビット整数引数が必要となります。最初の引数は
インタフェース番号であり、この実装では0です。2つの引数の処理を簡素化する
ために関数"set_intx2"を作成しました。

```c
// Set 2 integers in IOCTL variable
int ioctl_set_intx2(char *name, int wait_msec, int val1, int val2)
{
    int data[2] = {val1, val2};
 
    return(ioctl_cmd(WLC_SET_VAR, name, wait_msec, 1, data, 8));
}
```

## ネットワーク参加時の応答

ステータスの報告は非同期イベントメッセージの形式で行われます。参加する前に、
ioctl_enable_events() 関数を呼び出して受信したいイベントを指定しました。
この呼び出しではデコードを簡素化するために有効化されたイベントに対する
文字列値を格納しています。

メッセージはコマンド53でSDIOインタフェースをポーリングすることで取得されます。
メッセージが利用可能な場合、最初の2バイトは（リトルエンディアン形式の）長さで
あり、次の2バイトはその長さのビット単位補数です。メッセージがない場合は
返り値は0になります。

私のコードではまず12バイトのイベントヘッダーをロードしてデコードしてから
残りのメッセージを処理しています。たとえば、以下はアクセスポイント（AP）が
要求されたセキュリティ方式をサポートしていない場合の応答です。

```bash
67 00 98 ff 10 01 00 0e 00 20 00 00
len=67 seq=10 chan=01 hdrlen=0E flow=00 credit=20
 
00 00 20 00 00 01 00 01 00 00 b8 27 eb 6b 3d 7c ba 27 eb 6b 3d 7c 88 6c 80 01 00 3f 00 00 10 18
00 01 00 02 00 00 00 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 07 61 79 54 65 6b 20
77 6c 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 65 73 74 6e 65 74 00 00
dest=B827EB6B3D7C srce=BA27EB6B3D7C type=886C sub=8001 len=3F oui=1018 usr=01
ver=02 flags=00 type=00 status=01 reason=00 auth=00 dlen=07 addr=617954656B20
SET_SSID FAIL
```

トータル長（12バイトのヘッダーを含む）は0x0067 (103)です。これのビット単位
補数は0xff98です。デコードする際にはいくつか注意が必要です。メッセージの最初の
部分は通常のリトルエンディアンですが、後の部分はネットワークエンディアン
（ビッグエンディアン）形式で格納されています。デコードで最も重要な部分は
最後の行であり、イベント名（0、SET_SSID）とステータスコード（1、FAIL）を
示しています。

すべての応答がこの例のように理解しやすいと良いのですが、誤解を招くことも
あります。次はパスワードが正しくない場合の応答です。

```bash
AUTH SUCCESS
LINK SUCCESS
SET_SSID SUCCESS
PSK_SUP PARTIAL
PSK_SUP PARTIAL
DEAUTH_IND SUCCESS
```

明らかなエラーがあるのになぜこんなにも多くの成功が報告されているのか
理解できません。一方、成功したネットワーク接続が成功した場合は次のように
表示されます。

```bash
AUTH SUCCESS
LINK SUCCESS
SET_SSID SUCCESS
PSK_SUP UNSOLICITED
```

もう一つ、次のようなバイナリデータブロックも成功を示しています。

```bash
52 00 ad ff 14 02 00 0e 00 20 00 00
len=52 seq=14 chan=02 hdrlen=0E flow=00 credit=20
 
00 00 20 00 00 01 00 01 f5 00 ff ff ff ff ff ff 68 17 29 f6 b8 54 08 06 00 01 08 00 06 04 00 01
68 17 29 f6 b8 32 0a 01 01 cc 00 00 00 00 00 00 0a 01 01 c7 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00
dest=FFFFFFFFFFFF srce=681729F6B854 type=806
```

イベントフィールドがデコードされていないのは、これは実際にはイベントではなく
ネットワークフレームだからです。宛先アドレスがすべて1であることはこれが
ブロードキャスト送信であることを示しています。ネットワークが多くのブロード
キャストを送信することは珍しくなく、これらのブロードキャストは接続された
すべてのシステムでデコードされる必要があります。そのため、処理を行うように
ワイヤレスインタフェースはこれらのブロードキャストを忠実にソフトウェアに
送信しています。

これらのネットワークフレームは無線インターフェースが実際のネットワークに
接続されていることを示す手軽な方法ですが、それらを理解するにはすべての
ネットワーク通信の基盤となるTCP/IPプロトコルを学ぶ必要があります。その内容は
次のパートで説明します。

これまでのコードを実行したい場合は[前のパート](part5.md)の最後に手順が
説明されています。Windows用にはバッチファイル"make_join.bat"が、Linux用には
"make_join"が用意されています。

## 割り込み

TCP/IPスタックを考えると、ネットワークデータ（ネットワーク「フレーム」）が
到着したかことを迅速に検出する仕組みが必要になります。12バイトのSDIOデータ
要求を継続的に送信し、何かが返ってくることを期待する方法はまったく非効率的です。

CYW43438のデータシートで「割り込み」という単語を検索すると、SDIOデータライン1が
割り込みラインとしても機能することがわかります。この機能専用のピンは存在
しません。これは、通常4つのデータラインは浮遊状態（抵抗でハイレベルに保持
されている）であり、ブロック転送中にのみハイまたはローに駆動されるためです。
そのため、これらのデータラインがアイドル状態のとき、ワイヤレスチップは
データ転送を要求するためにそのうちの1つ（DATA1）をローに引き下げることが
できます。転送が開始されるとすぐにそのラインはデータビットを伝送する状態に
戻ります。

この設定はとても簡単であり、割り込みイネーブルレジスタに書き込みだけです。

```c
sdio_cmd52_writes(SD_FUNC_BUS, BUS_INTEN_REG, 0x07, 1);
```

値7にはマスター割り込みの有効化に加え、機能1と機能2の有効化も含まれます
[これらの2つの機能の詳細は不明です。ネットワークトラフィックでは機能1だけを
使用しているようです]。

割り込みの処理はI/Oピンをチェックして必要な読み取りサイクルを実行するだけの
作業です。

```c
if (gpio_in(SD_D1_PIN) == 0)
{
    while ((n=ioctl_get_event(&ieh, eventbuff, sizeof(eventbuff))) > 0)
        ..process the network data..
}
```

残念ながら、このアプローチはあまりうまく機能しません。割り込みラインは
低レベルのままになる傾向があり、存在しないデータを読み取ろうとする不要な
試行が頻繁に発生します。その理由はI/Oピンが再び高レベルに戻るように
割り込みは明示的に承認する必要があるからです。Broadcomのドライバはこの状況に
非同期メッセージングを無効化することで対処しています。割り込みピンが
アサートされると、割り込みステータスレジスタのRead/Writeサイクルを実行し、
割り込みをチェックして承認します。以下はこの方法の私の解釈であり、うまく
機能しているようです。

```c
// After security is set up, enable async events
ioctl_enable_evts(join_evts);
 
// Start joining a network
CHECK(ioctl_wr_data, WLC_SET_SSID, 100, &ssid, sizeof(ssid));
 
// Enable interrupts
sdio_cmd52_writes(SD_FUNC_BUS, BUS_INTEN_REG, 0x07, 1);
 
// ..wait until the events show we have joined the network, then..
 
// Disable events
ioctl_enable_evts(no_evts);
 
// Fetch a network frame
if (gpio_in(SD_D1_PIN) == 0)
{
    sdio_bak_read32(SB_INT_STATUS_REG, &val);
    if (val & 0xff)
    {
        sdio_bak_write32(SB_INT_STATUS_REG, val);
        if ((n=ioctl_get_event(&ieh, eventbuff, sizeof(eventbuff))) > 0)
            ...process the network data...
    }
}
```

コード開発の初期段階では、デバッグが格段に容易になるために割り込みの代わりに
ポーリングを使用する傾向があります。コードのデバッグが完了したら、実際のCPU
割り込みを使用するように切り替えます。任意のI/Oピンを割り込みトリガーとして
設定できるため、この変更は難しくないはずです。