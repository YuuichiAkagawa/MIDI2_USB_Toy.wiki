# macOS 15.6
macOS 14より対応。2020年のv1.0仕様から対応している。macOS 15ではv1.1仕様に対応済み。  
LinuxやWindowsとは異なり、デバイス側がUMPのみ対応(CI非対応)では接続できない。MIDI-CI Discoveryの応答が必要。

## USBキャプチャ
<a href="https://github.com/user-attachments/assets/e0ced32f-3bce-4374-9301-561fc4056fc6" target="_blank"><img width="50%" alt="macOS MIDI2.0 USB Packet Capture" src="https://github.com/user-attachments/assets/e0ced32f-3bce-4374-9301-561fc4056fc6" /></a>

USBのEnumeration完了後、空のSysEx(7bit)メッセージが送られてくる。目的は不明。

Endpoint Discoveryに対して Endpoint Info Notification Messageで UMP Version 1.1 で応答、Function Block Discoveryに対してFunction Block Info NotificationのMIDI-CI Message Version/Formatに「0x00」をセットで応答しても、MIDI-CI Discoveryが送られてくる。これに応答しないと認識されない。

また、Endpoint Discoveryのfilter flagに「0x1f」をセットしてくるが、Product Instance Id Notificationを応答するとしばらくUSB通信が停止してネゴシエーションに失敗する。そのため、本実装ではProduct Instance Id Notificationを応答しないようにしている。

## Logic Proでの動作
<a href="https://github.com/user-attachments/assets/81beb97c-d0cd-4f80-b649-71dc88978814" target="_blank"><img width="50%" alt="macOS-MIDI2-LogicPro" src="https://github.com/user-attachments/assets/81beb97c-d0cd-4f80-b649-71dc88978814" /></a>

MIDI 2.0を有効化することで使用可能。リストエディタに受信したMIDIデータが表示されるが、MIDIデータの表示形式が
- MIDI 1.0
- 0.0-127.9
- パーセント

の3種類しかないため、16bitや32bit値を見ることができない。小数を選択した場合、MIDI 1.0デバイスを接続しても小数値が表示されるため区別できない。  
上記画像ではパーセントを指定している。


## Audio MIDI設定のMIDI スタジオ
<a href="https://github.com/user-attachments/assets/7a8001d1-5611-4258-8337-1c352af0e32f" target="_blank"><img width="50%" alt="macOS-MIDI2-dump" src="https://github.com/user-attachments/assets/7a8001d1-5611-4258-8337-1c352af0e32f" /></a>

MIDI 2.0の入力、出力ともに0であるが、コントローラ側からMIDI CCメッセージが送信できている。どうすればここが1になるのか不明。MIDI-CIに完全に応答する必要があるのかもしれない。  
Logic Pro上では16itや32bit値を見ることができなかったため、上記画像ではUMPメッセージダンプするプログラムを作成してテストしている。  
このプログラムのソースコードは下記gistに置いてある。  
https://gist.github.com/YuuichiAkagawa/976af2ac606cb73f0e5f63ba8fab4e92

## MIDI 1.0 - MIDI 2.0相互変換
CoreMIDIが変換をしてくれる。  
MIDI 1.0キーボードを接続し、上記ダンププログラムを実行するとUMP(MIDI 2.0)を得ることができている。

<a href="https://github.com/user-attachments/assets/2ba19bbf-2df2-4262-b65c-592ef1e499c7" target="_blank"><img width="50%" alt="mac-midi2-rpipico-dump-m1" src="https://github.com/user-attachments/assets/2ba19bbf-2df2-4262-b65c-592ef1e499c7" /></a>

また、MIDI 2.0非対応のAbleton Live(12.2)にて MIDI2.0専用コントローラからMIDI1.0メッセージを受信できることを確認している。

<a href="https://github.com/user-attachments/assets/5771d204-bc46-44de-932a-f9e543ff86fb" target="_blank"><img width="50%" alt="macOS-MIDI2-MIDI1-Convert" src="https://github.com/user-attachments/assets/5771d204-bc46-44de-932a-f9e543ff86fb" /></a>
