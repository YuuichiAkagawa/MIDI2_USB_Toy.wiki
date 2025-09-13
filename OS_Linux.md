# Linux
Kernel 6.5より対応。コンパイルオプションで有効化する必要があるが、Ubuntu 24.04は対応済み。 
ALSA 1.2.10以降がMIDI 2.0対応(alsa-tools)。  
Ubuntu 24.04には1.2.9がインストールされているため、ソースからビルドする必要あり。

カーネルレイヤではMIDI-CIに対応していないため、上位のアプリケーションで実装する必要がある。

## USBキャプチャ
<a href="https://github.com/user-attachments/assets/524ab82c-5409-4d13-8797-8f27a4970eb1" target="_blank"><img width="50%" alt="Linux MIDI2 USB Packet Capture" src="https://github.com/user-attachments/assets/524ab82c-5409-4d13-8797-8f27a4970eb1" /></a>

macOSやWindowsとは違い、Endpoint DiscoveryやFunction Block Discoveryのfilter flagを1ビットずつ立てて個別に要求を送信する。(macOSやWindowsは全ビット立てて1回ずつ送信)

## Ubuntu 24.04
デフォルトでMIDI2有効、ALSA 1.2.9がインストールされているため、別途ソースからビルドする必要あり。  
比較のために1.2.9と1.2.14(/opt/alsa/bin)両方の実行結果を記載する。
```
$ grep VERSION= /etc/os-release
VERSION="24.04.3 LTS (Noble Numbat)"
$ uname -s -r -v -m
Linux 6.8.0-79-generic #79-Ubuntu SMP PREEMPT_DYNAMIC Tue Aug 12 14:42:46 UTC 2025 x86_64
$ grep MIDI /boot/config-6.8.0-79-generic
CONFIG_SND_RAWMIDI=m
CONFIG_SND_UMP_LEGACY_RAWMIDI=y
CONFIG_SND_SEQ_MIDI_EVENT=m
CONFIG_SND_SEQ_MIDI=m
CONFIG_SND_SEQ_MIDI_EMUL=m
CONFIG_SND_SEQ_VIRMIDI=m
CONFIG_SND_VIRMIDI=m
CONFIG_SND_USB_AUDIO_MIDI_V2=y
CONFIG_USB_F_MIDI=m
CONFIG_USB_F_MIDI2=m
CONFIG_USB_CONFIGFS_F_MIDI=y
CONFIG_USB_CONFIGFS_F_MIDI2=y
CONFIG_USB_MIDI_GADGET=m
CONFIG_HID_SENSOR_HUMIDITY=m
$ dpkg -l | grep alsa-utils
ii  alsa-utils                                    1.2.9-1ubuntu5                           amd64        Utilities for configuring and using ALSA

$ cat /proc/asound/cards
 0 [HDMI           ]: HDA-Intel - HDA Intel HDMI
                      HDA Intel HDMI at 0xaa134000 irq 54
 1 [PCH            ]: HDA-Intel - HDA Intel PCH
                      HDA Intel PCH at 0xaa130000 irq 55
 2 [PicoMIDI2      ]: USB-Audio - PicoMIDI2
                      example.com PicoMIDI2 at usb-0000:00:14.0-4, full speed

$ sudo aconnect -l
client 0: 'System' [type=カーネル]
    0 'Timer           '
        接続先: 142:0
    1 'Announce        '
        接続先: 142:0
client 14: 'Midi Through' [type=カーネル]
    0 'Midi Through Port-0'
client 24: 'RPiPicoMIDI2.0' [type=カーネル,card=2]
    0 'MIDI 2.0        '
    1 'Group 1 (RPiPicoMIDI2)'
client 142: 'PipeWire-System' [type=ユーザ,pid=1266]
    0 'input           '
        接続元: 0:1, 0:0
client 143: 'PipeWire-RT-Event' [type=ユーザ,pid=1266]
    0 'input           '
$ sudo aseqdump --version
aseqdump version 1.2.9
$ sudo aseqdump -p 24:0
Waiting for data. Press Ctrl+C to end.
Source  Event                  Ch  Data
 24:1   Control change          0, controller 30, value 1
 24:1   Control change          0, controller 30, value 2
 24:1   Control change          0, controller 30, value 3
 24:1   Control change          0, controller 30, value 4
 24:1   Control change          0, controller 30, value 6

$ sudo aseqdump -p 24:0 -u 2
aseqdump: invalid option -- 'u'
Usage: aseqdump [options]

Available options:
  -h,--help                  this help
  -V,--version               show version
  -l,--list                  list input ports
  -p,--port=client:port,...  source port(s)

$ sudo /opt/alsa/bin/aconnect -l
client 0: 'System' [type=カーネル]
    0 'Timer           '
        接続先: 142:0
    1 'Announce        '
        接続先: 142:0
client 14: 'Midi Through' [type=カーネル]
    0 'Midi Through Port-0'
client 24: 'RPiPicoMIDI2.0' [type=カーネル,UMP-MIDI2,card=2]
    0 'MIDI 2.0        '
    1 'Group 1 (RPiPicoMIDI2)'
client 142: 'PipeWire-System' [type=ユーザ,pid=1266]
    0 'input           '
        接続元: 0:1, 0:0
client 143: 'PipeWire-RT-Event' [type=ユーザ,pid=1266]
    0 'input           '
$ sudo /opt/alsa/bin/aseqdump --version
aseqdump version 1.2.14
$ sudo /opt/alsa/bin/aseqdump -p 24:0 -u 2
Waiting for data. Press Ctrl+C to end.
Source  Group    Event                  Ch  Data
 24:1   Group  0, Control change          0, controller 30, value 0x2000000
 24:1   Group  0, Control change          0, controller 31, value 0x2800000
 24:1   Group  0, Control change          0, controller 30, value 0x5000000
 24:1   Group  0, Control change          0, controller 31, value 0x7000000
 24:1   Group  0, Control change          0, controller 30, value 0x9000000
```
## CentOS Stream 9
5.14だがバックポートされているのか、デフォルトでMIDI2有効。ALSA 1.2.14がインストールされるため MIDI2.0利用可能。
```
$ cat /etc/centos-release
CentOS Stream release 9
$ uname -s -r -v -m
Linux 5.14.0-604.el9.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Aug 7 05:53:17 UTC 2025 x86_64
$ grep MIDI /boot/config-5.14.0-604.el9.x86_64
CONFIG_SND_RAWMIDI=m
CONFIG_SND_UMP_LEGACY_RAWMIDI=y
CONFIG_SND_SEQ_MIDI_EVENT=m
CONFIG_SND_SEQ_MIDI=m
CONFIG_SND_SEQ_MIDI_EMUL=m
CONFIG_SND_SEQ_VIRMIDI=m
CONFIG_SND_VIRMIDI=m
CONFIG_SND_USB_AUDIO_MIDI_V2=y
CONFIG_HID_SENSOR_HUMIDITY=m
$ rpm -qa | grep alsa-lib
alsa-lib-1.2.14-1.el9.x86_64
$ cat /proc/asound/cards
 0 [HID            ]: USB-Audio - USB Audio and HID
                      CSCTEK USB Audio and HID at usb-0000:00:14.0-4, full speed
 1 [PCH            ]: HDA-Intel - HDA Intel PCH
                      HDA Intel PCH at 0x6001118000 irq 132
 2 [PicoMIDI2      ]: USB-Audio - PicoMIDI2
                      example.com PicoMIDI2 at usb-0000:00:14.0-1, full speed

$ sudo aconnect -l
client 0: 'System' [type=カーネル]
    0 'Timer           '
    1 'Announce        '
client 14: 'Midi Through' [type=カーネル]
    0 'Midi Through Port-0'
client 24: 'RPiPicoMIDI2.0' [type=カーネル,UMP-MIDI2,card=2]
    0 'MIDI 2.0        '
    1 'Group 1 (RPiPicoMIDI2)'
$ sudo aseqdump -p 24:0 -u 2
Waiting for data. Press Ctrl+C to end.
Source  Group    Event                  Ch  Data
 24:1   Group  0, Control change          0, controller 30, value 0x2000000
 24:1   Group  0, Control change          0, controller 30, value 0x3800000
 24:1   Group  0, Control change          0, controller 30, value 0x4800000
 24:1   Group  0, Control change          0, controller 30, value 0x5800000
 24:1   Group  0, Control change          0, controller 31, value 0x2800000
```

## MIDI 1.0 - MIDI 2.0相互変換
ALSAが変換を行う。下記画像はaseqdumpの実行結果を比較したもの。それぞれ -u 2, -u 1, -u 0オプションで実行。  
左がUMP(MIDI2.0)、 中央がUMP(MIDI2.0)、右がMIDI1.0。
<a href="https://github.com/user-attachments/assets/474165f5-a885-460a-9864-447733afdbd2" target="_blank"><img width="100%" alt="Linux-MIDI2-M1M2Conv" src="https://github.com/user-attachments/assets/474165f5-a885-460a-9864-447733afdbd2" /></a>

MIDI 1.0機器を接続しても同様の結果が得られる。下記はnanoKEY Studioでの実行結果。
```
$ aconnect -l
client 0: 'System' [type=カーネル]
    0 'Timer           '
        接続先: 142:0
    1 'Announce        '
        接続先: 142:0
client 14: 'Midi Through' [type=カーネル]
    0 'Midi Through Port-0'
client 24: 'nanoKEY Studio' [type=カーネル,card=2]
    0 'nanoKEY Studio nanoKEY Studio _'
```

<a href="https://github.com/user-attachments/assets/72248f27-8c90-41ff-bc45-fdc70107b6d2" target="_link"><img width="100%" alt="Linux-MIDI1-M1M2Conv" src="https://github.com/user-attachments/assets/72248f27-8c90-41ff-bc45-fdc70107b6d2" /></a>
