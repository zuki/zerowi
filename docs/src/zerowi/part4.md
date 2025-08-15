# パート4: ファームウェアのロード

前回のポストでは、WiFiチップにいくつかのコマンドを送信し、応答を受け取りました。
チップに有用な動作をさせるためには、その内部CPUをプログラムする必要があります。
ROMにはコードが格納されていないからです。

ROMにはチップが持つリソースの種類とその位置を示す構成テーブルが格納されて
います。これによりすべてのチップバリエーションを単一のドライバでプログラミング
することができます。しかし、これらのテーブルの解析は簡単ではありません。私が
見つけた最もシンプルなコードはPlan9ドライバ（詳細はこのブログのパート1を参照）
にありますが、そのコードはやや理解のしにくいものです。以下はZeroW用のパーサ
出力（値は16進数）です。

```bash
chip ID A9A6 hex, 43430 decimal
coreid 800, corerev 31
  chipcommon 18000000
coreid 812, corerev 27
  d11ctl 18101000
coreid 829, corerev 15
  sdregs 18002000
  sdiorev 15
coreid 82a, corerev 9
  armcore 82a (ARMcm3)
  armregs 18003000
coreid 80e, corerev 16
  socramregs 18004000
```

これらはチップ内のIP (Intellectual Property) コアとそのメモリマップ内の配置
位置だと思いますが、ドキュメントがないため多くの推測が必要になります。そのため、
構成テーブルは無視することにし、Linuxドライバがデコードを行った後のアドレスを
そのまま使用することにしました。これにより私のドライバの柔軟性は大幅に低下
します。新しいチップごとにアドレスを変更する必要があるからです。ただし、
チップの種類は多くないため、変更が必要な定義はごくわずかです。

最も重要な番号はチップIDです。これはA9A6（16進数）である必要があります。
そのため、チップがこれに一致しているかを確認するといいでしょう。パート3で
私のコードはSDIOの初期化を一部実施しました。ここではその続きを行います。

```c
// SD function numbers
#define SD_FUNC_BUS     0
#define SD_FUNC_BAK     1
#define SD_FUNC_RAD     2
 
// Maximum block sizes
#define SD_BAK_BLK_BYTES    64
#define SD_RAD_BLK_BYTES    512
 
// [0.243831] Set bus interface
sdio_cmd52_writes(SD_FUNC_BUS, BUS_SPEED_CTRL_REG, 0x03, 1);
sdio_cmd52_writes(SD_FUNC_BUS, BUS_BI_CTRL_REG, 0x42, 1);
// [17.999101] Set block sizes
sdio_cmd52_writes(SD_FUNC_BUS, BUS_BAK_BLKSIZE_REG, SD_BAK_BLK_BYTES, 2);
sdio_cmd52_writes(SD_FUNC_BUS, BUS_RAD_BLKSIZE_REG, SD_RAD_BLK_BYTES, 2);
```

SD機能番号によりコマンド52とコマンド53はチップ内の3つの異なるインタフェースに
アクセスできます。これは"ソフトウェア機能"ではなく"ハードウェア機能"と
考えるべきです。SDIOバスインタフェースは"バス"機能を使用して構成し、
（パート2で説明したとおり）高速モードに設定します。その後、バックプレーン 
("BAK") とラジオ ("RAD") 機能のブロックサイズを設定します。これらのサイズは
ハードウェアにより64バイトと512バイトに制限されています。これらのブロック
サイズはコマンド53がマルチブロックモードで動作する際に使用されます。

```c
#define BAK_BASE_ADDR           0x18000000     // CHIPCOMMON_BASE_ADDRESS
 
// [17.999944] Enable I/O 
sdio_cmd52_writes(SD_FUNC_BUS, BUS_IOEN_REG, 1<<SD_FUNC_BAK, 1);
if (!sdio_cmd52_reads_check(SD_FUNC_BUS, BUS_IORDY_REG, 0xff, 2, 1))
    log_error(0, 0);
// [18.001750] Set backplane window
sdio_bak_window(BAK_BASE_ADDR);
// [18.001905] Read chip ID 
sdio_cmd53_read(SD_FUNC_BAK, SB_32BIT_WIN, u32d.bytes, 4);
```

ここでは"bus"機能を使用して"backplane"インタフェースを有効にしています。
デフォルトではチップ内のIPコアは節電のために無効化されており、有効化する
必要があります。2行目のコードはコアが実際に電源投入されたかどうかを確認して
います（I/O有効化 → I/O準備完了）。バックプレーン機能が有効化されたら
共通ベースアドレス（Plan9ドライバでは"chipcommon"）を指すウィンドウを設定し、
読み取りを行います。その結果、正しい値である16進数値`A6 A9 41 15`が得られます。
ただし、バックプレーンウィンドウに関する説明が必要です。

## バックプレーンウィンドウ

ここで使用しているコマンドCMD52とCMD53は17ビットのアドレス範囲しか持たない
ことを思い出すでしょう。にもかかわらず、チップは内部では32ビットのアドレスを
使用しています。これを処理する方法は、24ビットの値をバックプレーンレジスタの
先頭3バイトに書き込むことで内部空間のオフセットとして機能させるものです。

```c
// Backplane window
#define SB_32BIT_WIN    0x8000
#define SB_ADDR_MASK    0x7fff
#define SB_WIN_MASK     (~SB_ADDR_MASK)
 
// Set backplane window, don't set if already OK
void sdio_bak_window(uint32_t addr)
{
    static uint32_t lastaddr=0;
     
    addr &= SB_WIN_MASK;
    if (addr != lastaddr)
        sdio_cmd52_writes(SD_FUNC_BAK, BAK_WIN_ADDR_REG, addr>>8, 3);
    lastaddr = addr;
}
// Do 1 - 4 CMD52 writes to successive addresses
int sdio_cmd52_writes(int func, int addr, uint32_t data, int nbytes)
{
    int n=0;
 
    while (nbytes--)
    {
        n += sdio_cmd52(func, addr++, (uint8_t)data, SD_WR, 0, 0);
        data >>= 8;
    }
    return(n);
}
```

このウィンドウ方式は単純なものであり、下位15ビットはオフセットにより、
上位17ビットはウィンドウにより与えられることが重要です。この2つの値が
同時に加算されることはありません。さらに複雑な点（いや、本当に）は、
下位15ビットのアドレス空間には2つのコピーが存在することです。0x0 – 0x7fffは
バイトアクセスであり、0x8000 – 0xffffは32ビットワードアクセス
（オフセット SB_32BIT_WIN）です。

具体的な例として、CPU IDを取得する際のRPiドライバの分析を以下に示します。

```bash
18.001455 * Cmd 52 92001400 Wr BAK  1000A 00
18.001481 * Rsp 52 00001000 Flags 10 data 00
18.001618 * Cmd 52 92001600 Wr BAK  1000B 00
18.001644 * Rsp 52 00001000 Flags 10 data 00
18.001750 * Cmd 52 92001818 Wr BAK  1000C 18 Bak Win 180000
18.001777 * Rsp 52 00001018 Flags 10 data 18
18.001905 * Cmd 53 15000004 Rd BAK  180000:8000 len 4
  Data   4 bytes: a6 a9 41 15 *
```

3つのCMD52書き込みサイクルでウィンドウアドレスを設定し、その後、32ビット
領域内のオフセットを使って4バイトの読み出しサイクルが実行されています。
"win 180000"と"180000:8000"というラベルは私の分析コードのもので、ウィンドウ
値を保存し、その後の読み出しサイクルで繰り返しています。

## ファームウェアファイル

さまざまなファームウェアバージョンが使用可能です（Cypress WICED 参照）が
私は[こちら](https://github.com/RPi-Distro/firmware-nonfree/blob/master/brcm/brcmfmac43430-sdio.bin)から
入手可能なRPiドライバと同じバージョンを使用しています。そのサイズは約300KBで
あり、最終的にはSDカードのファイルシステムに保存されますが、当面はより
シンプルな保存方法が望ましかったため、標準のRPiユーティリティでプログラミング
可能な外部SPIメモリデバイスを接続しました。このデバイスは読み出しが非常に
簡単です。

この追加のハードウェアは必須ではありません。ソースコードにはファームウェア
ファイルをバイナリイメージにリンクするための`INCLUDE_FIRMWARE`オプションが
あります。機能は同じですがターゲットのシリアルリンク経由で読み込むより時間が
かかります。

![外部SPIメモリデバイス](zw_spi_mem_dev.png)

使用したデバイスはEN25Q80Bであり、1メガバイトのシリアルフラッシュメモリを
搭載しています。MikroElektronikaではZeroWに簡単に接続できる小型の
[フラッシュクリック](https://www.mikroe.com/flash-click)ボードを販売しています。
接続は次のようにします。

| MicroE pin | RPi pin |
|:-----------|:-------:|
| Gnd | 25 |
| 3V3 | 17 |
| SDI | 19 |
| SDO | 21 |
| SCK | 23 |
| CS  | 24 |

これは標準的なLinuxディストリビューションに付属している以下のユーティリティを
使用してプログラムできます。

```bash
objcopy -F binary brcmfmac43430-sdio.bin flash.bin --pad-to 0x100000
sudo apt install flashrom
sudo modprobe spi_bcm2835
flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=1000 -w flash.bin
```

使用したflashromのバージョンではEonチップが完全にサポートされていないという
警告が表示されますがプログラムは正常にできます。チップの読み取りは非常に
簡単です。

```c
#define SPI0_BASE       (REG_BASE + 0x204000)
#define SPI0_CS         (uint32_t *)SPI0_BASE
#define SPI0_FIFO       (uint32_t *)(SPI0_BASE + 0x04)
#define SPI0_CLK        (uint32_t *)(SPI0_BASE + 0x08)
#define SPI0_DLEN       (uint32_t *)(SPI0_BASE + 0x0c)
#define SPI0_DC         (uint32_t *)(SPI0_BASE + 0x14)
 
#define SPI0_CE0_PIN    8
#define SPI0_MISO_PIN   9
#define SPI0_MOSI_PIN   10
#define SPI0_SCLK_PIN   11
 
// Initialise flash interface (SPI0)
void flash_init(int khz)
{
    gpio_set(SPI0_CE0_PIN, GPIO_ALT0, GPIO_NOPULL);
    gpio_set(SPI0_MISO_PIN, GPIO_ALT0, GPIO_PULLUP);
    gpio_set(SPI0_MOSI_PIN, GPIO_ALT0, GPIO_NOPULL);
    gpio_set(SPI0_SCLK_PIN, GPIO_ALT0, GPIO_NOPULL);
    *SPI0_CS = 0x30;
    *SPI0_CLK = CLOCK_KHZ / khz;
}
 
// Set / clear SPI chip select
void spi0_cs(int set)
{
    *SPI0_CS = set ? *SPI0_CS | 0x80 : *SPI0_CS & ~0x80;
}
 
// Start a flash read cycle (EN25Q80 device)
void flash_open_read(int addr)
{
    uint8_t rxdata[4], txdata[4]={3, (uint8_t)(addr>>16), (uint8_t)(addr>>8), (uint8_t)(addr)};
     
    spi0_cs(1);
    spi0_xfer(txdata, rxdata, 4);
}
// Read next block
void flash_read(uint8_t *dp, int len)
{
    while (len--)
    {
        *SPI0_FIFO = 0;
        while((*SPI0_CS & (1<<17)) == 0) ;
        *dp++ = *SPI0_FIFO;
    }
}
// End a flash cycle
void flash_close(void)
{
    spi0_cs(0);
}
```

この作業が面倒な場合はソースコードのINCLUDE_FIRMWAREオプションを設定する
だけで、ファームウェアファイルをメインの実行可能ファイルにリンクさせることが
できます。

## ファイルアップロード

コードをアップロードする前にさらに多くの初期化作業が必要です。ここでは説明
しませんが、さらに34のコマンドを実行します。説明しないのは主にドキュメントが
ないためにそれらを理解するのが難しいからです。現時点ではソースコードが唯一の
説明となります。

ファイルの転送プロセスは先ほど説明したウィンドウ方式によりやや複雑になって
います。32Kごとにウィンドウを移動させる必要があるからです。コマンド53は
マルチブロックモードで使用するため、複数のデータブロックに対してコマンドを
1つ発行します。

```c
// Upload blocks of firmware from flash to chip RAM
int write_firmware(void)
{
    int len, n=0, nbytes=0, nblocks;
    uint32_t addr;
 
    flash_open_read(0);
    while (nbytes < FIRMWARE_LEN)
    {
        addr = sdio_bak_addr(nbytes);
        len = MIN(sizeof(txbuffer), FIRMWARE_LEN-nbytes);
        nblocks = len / SD_BAK_BLK_BYTES;
        if (nblocks > 0)
        {
            flash_read(txbuffer, nblocks*SD_BAK_BLK_BYTES);
            n = sdio_write_blocks(SD_FUNC_BAK, SB_32BIT_WIN+addr, txbuffer, nblocks);
            if (!n)
                break;
            nbytes += nblocks * SD_BAK_BLK_BYTES;
        }
        else
        {
            flash_read(txbuffer, len);
            txbuffer[len++] = 1;
            sdio_cmd53_write(SD_FUNC_BAK, SB_32BIT_WIN+addr, txbuffer, len);
            nbytes += len;
        }
    }
    flash_close();
    return(nbytes);
}
// Write multiple 64-byte command 53 blocks (max 32K in total)
int sdio_write_blocks(int func, int addr, uint8_t *dp, int nblocks)
{
    int n=0;
    SDIO_MSG rspx, cmd={.cmd53 = {.start=0, .cmd=1, .num=53,
        .wr=1, .func=func, .blk=1, .inc=1, .addrh=(uint8_t)(addr>>15)&3,
        .addrm=(uint8_t)(addr>>7), .addrl=(uint8_t)(addr&0x7f),
        .lenh=(uint8_t)(nblocks>>8)&1, .lenl=(uint8_t)nblocks, .crc=0, .stop=1}};
 
    clk_0(1);
    add_crc7(cmd.data);
    log_msg(&cmd);
    sdio_cmd_write(cmd.data, MSG_BITS);
    if (sdio_rsp_read(rspx.data, MSG_BITS, SD_CMD_PIN))
    {
        gpio_write(SD_D0_PIN, 4, 0xf);
        gpio_mode(SD_D0_PIN, GPIO_OUT);
        gpio_mode(SD_D1_PIN, GPIO_OUT);
        gpio_mode(SD_D2_PIN, GPIO_OUT);
        gpio_mode(SD_D3_PIN, GPIO_OUT);
        while (n++ < nblocks)
        {
            sdio_block_out(dp, SD_BAK_BLK_BYTES);
            sdio_rsp_read(rspx.data, BLOCK_ACK_BITS, SD_D0_PIN);
            dp += SD_BAK_BLK_BYTES;
            clk_0(2);
        }
        gpio_mode(SD_D0_PIN, GPIO_IN);
        gpio_mode(SD_D1_PIN, GPIO_IN);
        gpio_mode(SD_D2_PIN, GPIO_IN);
        gpio_mode(SD_D3_PIN, GPIO_IN);
    }
    clk_0(1);
    return(n);
}
```

これが完了したら[ここ](https://raw.githubusercontent.com/RPi-Distro/firmware-nonfree/master/brcm/brcmfmac43430-sdio.txt)からダウンロードできる
構成データをロードする必要があります。事前に簡単な処理が必要です。具体的には
コメント行を削除し、改行文字をすべてヌル文字に置き換える必要があります。
ファイルが小さいのでコマンド53は単一ブロックモードで使用します。

```c
// Upload blocks of config data to chip NVRAM
int write_nvram(void)
{
    int nbytes=0, len;
 
    sdio_bak_window(0x078000);
    while (nbytes < config_len)
    {
        len = MIN(config_len-nbytes, SD_BAK_BLK_BYTES);
        sdio_cmd53_write(SD_FUNC_BAK, 0xfd54+nbytes, &config_data[nbytes], len);
        nbytes += len;
    }
    return(nbytes);
}
```

さらに12個の初期化コマンドを実行したら、コードが正常に読み込まれたかどうかを
確認できます。

```c
usdelay(50000);
if (!sdio_cmd52_reads(SD_FUNC_BAK, BAK_CHIP_CLOCK_CSR_REG, &u32d.uint32, 1) || u32d.uint8!=0xd0)
    log_error(0, 0);
// [19.190728]
sdio_cmd52_writes(SD_FUNC_BAK, BAK_CHIP_CLOCK_CSR_REG, 0xd2, 1);
sdio_bak_write32(SB_TO_SB_MBOX_DATA_REG, 0x40000);
sdio_cmd52_writes(SD_FUNC_BUS, BUS_IOEN_REG, (1<<SD_FUNC_BAK) | (1<<SD_FUNC_RAD), 1);
sdio_cmd52_reads(SD_FUNC_BUS, BUS_IORDY_REG, &u32d.uint32, 1);
usdelay(100000);
if (!sdio_cmd52_reads(SD_FUNC_BUS, BUS_IORDY_REG, &u32d.uint32, 1) || u32d.uint8!=0x06)
    log_error(0, 0);
```

最初の値が0xD0で、2番目の値が0x6であれば問題ありません。その後、さらに
21個の初期化コマンドを実行するとチップで何か有用なことを行うことができる
ようになります。

**訳注**: 現在、オリジナルブログで引用されているサイトからはファームウェアは
ダウンロードできない。https://gitlab.com/kernel-firmware/linux-firmware/-/tree/main/brcm?ref_type=heads からダウンロードできるようである。