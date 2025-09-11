# USB MIDI 2.0 (UMP) コントローラの開発に関する情報
## はじめに
MIDI 2.0のうちUMPに対応するための情報です。MIDI-CIは扱いません。  
2023年に改訂されたMIDI 2.0 Version 1.1仕様に基づきます。MIDI-CIのProtocol Negotiationが非推奨になったことでMIDI-CIの実装が必須でなくなり、MIDI 2.0対応することが可能となりました。(しかしながら、macOS 15.6はMIDI-CI Discoveryを要求する)

本プロジェクトの開発で得られた知見を共有する目的で書かれています。各種仕様書と実際の動作の振る舞いを拠り所にしていますが、解釈の誤り等のが含まれている可能性があります。予めご了承ください。

## マイコンの状況
tinyUSB + midi2-dev/tusb_ump + midi2-dev/AM_MIDI2.0Lib で開発可能です。本プロジェクトもこの構成で作られています。

ホスト側についてもUMPのみであれば、Arduino UNOR R3レベルでも実装は可能です。  
[実験的な実装](https://x.com/YuuichiAkagawa/status/1957442936687464751)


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
- ライブラリなど
  - [midi2-dev/tusb_ump](https://github.com/midi2-dev/tusb_ump)
  - [midi2-dev/AM_MIDI2.0Lib](https://github.com/midi2-dev/AM_MIDI2.0Lib)
  - [USB Descriptor Builder](https://midi2-dev.github.io/usbMIDI2DescriptorBuilder/)
  - [MIDI2_USB_Dev](https://github.com/kb-showhey/MIDI2_USB_Dev)
