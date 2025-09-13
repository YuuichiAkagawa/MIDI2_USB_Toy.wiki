# MIDI 2.0(UMP)USBコントローラの開発に関する情報
## はじめに
MIDI 2.0のうちUMPに対応するための情報です。MIDI-CIは扱いません。  
2023年に改訂されたMIDI 2.0 Version 1.1仕様に基づきます。MIDI-CIのProtocol Negotiationが非推奨になったことでMIDI-CIの実装が必須でなくなり、MIDI 2.0対応することが可能となりました。(しかしながら、macOS 15.6はMIDI-CI Discoveryを要求する)

本プロジェクトの開発で得られた知見を共有する目的で書かれています。各種仕様書と実際の動作の振る舞いを拠り所にしていますが、解釈の誤り等のが含まれている可能性があります。予めご了承ください。

## マイコンの状況
tinyUSB + midi2-dev/tusb_ump + midi2-dev/AM_MIDI2.0Lib で開発可能です。本プロジェクトもこの構成で作られています。

<img width="50%" alt="RPiPicoMIDI2" src="https://github.com/user-attachments/assets/c449dd4e-171f-4008-bebb-3e3d1ce59fa6" />


ホスト側についてもUMPのみであれば、Arduino UNOR R3レベルでも実装は可能です。  
[実験的な実装](https://x.com/YuuichiAkagawa/status/1957442936687464751)

## USB MIDI 2.0
### USB MIDI 1.0からの主な変更点
#### ディスクリプタ
- MIDI 1.0との互換性確保のため、Interface DescriptorにMIDI1.0用とMIDI2.0用の2つを格納。```bAlternateSetting```をMIDI 1.0が```0x00```(従来通り)、MIDI 2.0が```0x01```
- MIDIStreaming Interface Header Descriptorの```bcdMSC```が```0x200```
- MIDIStreaming Data Endpoint Descriptorの```bDescriptorSubType```が```MS_GENERAL_2_0(=0x02)```
- MIDI Jackの概念が廃止され、UMPのFunction Blockを表現するGroup Terminal Blockに置き換え
- Jack廃止に伴い、MIDI IN Jack/MIDI OUT Jack/MIDI Element Descriptor廃止
- Group Terminal Block Descriptor追加
- Endpointの```bmAttributes```がBulkだけでなくInterruptにも対応
#### データ
- データ表現が、イベントパケット4バイトから4～16バイトに(UMPそのもの)
- イベントパケット0バイト目のCable NumberやCINは廃止

### USBにおけるUMPのバイトオーダー
UMPは32bit値であるが、バイトオーダーに関する取り決めはない。各処理系の都合の良い順で取り扱うことが可能であるが、
ドキュメント等ではMSBファースト(ビッグエンディアン)で表現される。  
一方、USB MIDI 2.0ではLSBファースト(リトルエンディアン)と定められている。

<a href="https://github.com/user-attachments/assets/0a7ec91c-0fd4-416f-87cd-27e85e742603" target="_blank"><img width="1534" alt="USBPacketM1vsM2" src="https://github.com/user-attachments/assets/0a7ec91c-0fd4-416f-87cd-27e85e742603" /></a>

## 各デスクトップOSの状況
- [macOS 15.6](OS_macOS_15_6)
- [Linux](OS_Linux)
- [Windows 11](OS_Windows_11)

## リンク
- [MIDI 2.0 Specification](https://midi.org/midi-2-0)
  - [MIDI 2.0 Specification Overview](https://midi.org/midi-2-0-core-specification-collection/)
  - [Universal MIDI Packet (UMP) Format an MIDI 2.0 Protocol](https://midi.org/universal-midi-packet-ump-and-midi-2-0-protocol-specification/)
  - [MIDI Capability Inquiry (MIDI-CI)](https://midi.org/midi-ci-specification/)
- [USB Class Definition for MIDI Devices v2.0](https://www.usb.org/document-library/usb-class-definition-midi-devices-v20)
- [atsushienoさんのMIDI2.0本](https://xamaritans.booth.pm/)

- OS関連
  - [CoreMIDI](https://developer.apple.com/documentation/coremidi?language=objc)
  - [MIDI 2.0 on Linux](https://docs.kernel.org/sound/designs/midi-2.0.html)
  - [Windows MIDI Services](https://github.com/microsoft/MIDI)

- ライブラリなど
  - [midi2-dev/tusb_ump](https://github.com/midi2-dev/tusb_ump)
  - [midi2-dev/AM_MIDI2.0Lib](https://github.com/midi2-dev/AM_MIDI2.0Lib)
  - [USB Descriptor Builder](https://midi2-dev.github.io/usbMIDI2DescriptorBuilder/)
  - [MIDI2_USB_Dev](https://github.com/kb-showhey/MIDI2_USB_Dev)

