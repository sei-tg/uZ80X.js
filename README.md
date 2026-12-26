# uZ80X.js

[English](#english) | [日本語](#日本語)

## English

uZ80X.js is an emulator for the uZ80X processor, written in JavaScript.
uZ80X is a Z80-compatible CPU extended to a 32-bit address space
(16-bit page + 16-bit base address), designed so that legacy Z80 code
keeps running unmodified while upper memory becomes usable.

This emulator implements the U-mode Base ISA. It is based on
[Z80.js](https://github.com/DrGoldfire/Z80.js) by Molly Howell,
extended with the uZ80X U-mode instructions and mechanisms:
page-based addressing with the SPT (SP Table), long jump/call
(JPU / CALLS / CALLU / RETU) with marker-based returns, UA-prefixed
upper-page access, flat 32-bit data addressing via RX/RY/RZ/RSP,
CPUC-based mode switching, and R800 multiply instructions.

Specification: https://sei.2-d.jp/uZ80X/

Using the emulator is fairly simple; just call the uZ80X constructor,
passing it an object I call the emulator core. This object should
contain the following functions:

```
mem32_read(address)
mem32_write(address, value)
io32_read(port)
io32_write(port, value)
```

Note that these are 32-bit interfaces, unlike the 16-bit interfaces
of the original Z80.js, which are not available here. The address
is a full 32-bit value (page in the upper 16 bits, base address in
the lower 16 bits), used for all memory access: the current
execution page, upper-page access, flat addressing, and SPT access.
The I/O port is likewise a 32-bit value.

There are no other parameters required from you in order to set up
the emulator.

The constructor will return an object containing the following
functions, which are the entire public interface to the uZ80X:

```
reset()
```

Resets the processor. This need not be called at power-up, but it
can be. After reset the CPU is in Z-mode (pure Z80 compatibility)
with CPUC locked; U-mode is entered via the CPUC instruction.

```
run_instruction()
```

Runs the instruction the program counter is currently pointing at,
and advances the program counter to the next instruction, then
returns the number of T cycles (time cycles, as opposed to machine
or M cycles) that instruction took. If an interrupt was triggered
during this instruction, the cycles used to handle it will be
included.

```
interrupt(non_maskable, data)
```

Triggers an interrupt. non_maskable should be true if the interrupt
is a non-maskable interrupt, and data should contain the value being
placed on the data bus, if any (not needed if only NMI's or interrupt
mode 1 are being used). In U-mode, interrupts are handled on the IU
page via the long-call mechanism.

```
getState()
```

Returns an object representing the internal state of the uZ80X.
This can be used as part of an emulator state save routine, a
debugger, or anything else that needs to see what's up inside the
CPU.

```
setState(state)
```

Replaces the entire internal state of the uZ80X with the given state
object, in the format returned by getState.

And that's all you need to know about how to use the emulator.

### Verification

The classic Z80 part passes ZEXDOC (67/67) in both Z-mode and
U-mode with byte-identical logs, and ZEXALL with a single failure
(the known BIT X/Y flag issue below). The U-mode extensions are
covered by dedicated test suites (instruction conformance, boundary
conditions, cycle counts, nested interrupts and long calls).

### Known Issues

The undocumented flags, sometimes called the X and Y flags, or the
3 and 5 flags, will most likely take on incorrect values as the
result of a BIT n, (HL) instruction. This is inherited from the
original Z80.js.

Memory refresh is not emulated. The R register exists and maintains
its value, incrementing on each opcode/prefix fetch, but it isn't
used in any way aside from the LD A, R instruction.

### License

This code is based on Z80.js, copyright Molly Howell and
contributors, made available under the MIT license. The uZ80X
extensions are copyright sei.t. The whole is made available under
the MIT license; see the LICENSE.md file in this repository.

---

## 日本語

uZ80X.jsは、uZ80XプロセッサのエミュレータをJavaScriptで実装した
ものです。uZ80XはZ80互換CPUを32bitアドレス空間（16bitページ＋
16bit基本アドレス）に拡張したもので、従来のZ80コードを無改造で
動かしたまま、上位メモリを利用できるように設計されています。

本エミュレータはU-mode Base ISAを実装しています。
Molly Howell氏の[Z80.js](https://github.com/DrGoldfire/Z80.js)を
ベースに、uZ80XのU-mode命令と機構、すなわちSPT（SPテーブル）に
よるページ単位のアドレス管理、マーカーリターンによるロング
ジャンプ／コール（JPU／CALLS／CALLU／RETU）、UAプレフィックスに
よる上位ページアクセス、RX/RY/RZ/RSPによる32bitフラットな
データアクセス、CPUCによるモード切り替え、R800乗算命令などを
追加したものです。

仕様書：https://sei.2-d.jp/uZ80X/

使い方は簡単で、エミュレータコアと呼ぶオブジェクトを渡して
uZ80Xコンストラクタを呼ぶだけです。このオブジェクトには以下の
関数が必要です。

```
mem32_read(address)
mem32_write(address, value)
io32_read(port)
io32_write(port, value)
```

オリジナルのZ80.jsの16bitインターフェースとは異なり、こちらは
32bitインターフェースです。16bitインターフェースは削除されて
使うことができません。アドレスは32bit値（上位16bitがページ、
下位16bitが基本アドレス）で、現在の実行ページ、上位ページ
アクセス、フラットアクセス、SPTアクセスなど、全てのメモリ
アクセスに使われます。I/Oポートも同様に32bit値です。

エミュレータのセットアップに必要なパラメータはこれだけです。

コンストラクタは以下の関数を持つオブジェクトを返します。これが
uZ80Xの公開インターフェースの全てです。

```
reset()
```

プロセッサをリセットします。電源投入時に呼ぶ必要はありませんが、
呼んでも構いません。リセット後はZ-mode（純粋なZ80互換）で
CPUCはロック状態となり、U-modeへはCPUC命令で移行します。

```
run_instruction()
```

プログラムカウンタが指す命令を実行し、次の命令へ進めて、その
命令にかかったTサイクル数（マシンサイクルではなく時間サイクル）
を返します。命令実行中に割り込みが発生した場合は、その処理に
かかったサイクルも含まれます。

```
interrupt(non_maskable, data)
```

割り込みを発生させます。non_maskableはノンマスカブル割り込みの
場合にtrue、dataはデータバスに置かれる値です（NMIと割り込み
モード1だけを使う場合は不要です）。U-modeでは割り込みは
ロングコール機構によりIUページで処理されます。

```
getState()
```

uZ80Xの内部状態を表すオブジェクトを返します。エミュレータの
ステートセーブやデバッガなど、CPU内部を見る必要がある用途に
使えます。

```
setState(state)
```

getStateが返す形式のステートオブジェクトで、uZ80Xの内部状態を
丸ごと置き換えます。

エミュレータの使い方として知っておく必要があるのはこれだけです。

### 検証

従来Z80部分は、Z-mode／U-mode両モードでZEXDOC（67/67）を
バイト単位で同一のログで通過し、ZEXALLは既知のBIT X/Yフラグの
1件を除いて通過します。U-mode拡張部分は専用テストスイート
（命令適合、境界条件、サイクル数、多重割り込みとロングコール）
で検証されています。

### 既知の問題

非公式フラグ、いわゆるX/Yフラグ（3/5フラグ）は、BIT n,(HL)
命令の結果として正しくない値になる可能性が高いです。これは
オリジナルのZ80.jsから引き継いだものです。

メモリリフレッシュはエミュレートされません。Rレジスタは存在し、
オペコード／プレフィックスのフェッチごとにインクリメントされて
値を保持しますが、LD A,R命令以外では使われません。

### ライセンス

本コードは、Molly Howell氏とコントリビューターの著作物である
Z80.js（MITライセンス）をベースにしています。uZ80X拡張部分の
著作権はsei.tにあります。全体としてMITライセンスで提供されます。
詳細は本リポジトリのLICENSE.mdを参照してください。
