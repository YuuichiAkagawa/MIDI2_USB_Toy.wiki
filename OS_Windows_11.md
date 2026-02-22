# Windows 11
2025/2より Windows 11 Insider Preview(Canary) + Windows MIDI Services(Preview)で利用可能。2026/2/20にRC2がリリース。  
2026/2より 25H2向けにWindows UpdateでUSB MIDI 2.0ドライバと Windows MIDIサービスが順次展開開始。設定アプリ等は2026/2/11現在未配信。  
[Windows MIDI Services is coming to Your PC!](https://microsoft.github.io/MIDI/)

## USBキャプチャ
<a href="https://github.com/user-attachments/assets/19c1f23f-c942-43b3-a28e-1780d7aa2dec" target="_blank"><img width="50%" alt="Win11 MIDI2.0 USB Packet Capture" src="https://github.com/user-attachments/assets/19c1f23f-c942-43b3-a28e-1780d7aa2dec" /></a>

MIDI 2.0仕様上明記されていないため正しい動作か判断できないが、Endpoint Discoveryに対してStream Configuraion Notification応答を受信するとWindows側からデバイス向けにStream Configuration Notificationが送られる。  
Stream Configuration Requestへの応答としてのStream Configuration Notificationを受信時に変更が無いことを通知するためにStream Configuration Notificationを送信するケースがあると思われるがこれに該当しない。  
本来であれば、macOSの動作と同様にStream Configuration Requestを送信すべきであると考える。  
ソースコードを見ると、Endpoint DiscoveryとStream Configuration RequestとでStream Configuration Notificationの受信を区別していないためこのような動作になっているものと推測する。  
https://github.com/microsoft/MIDI/blob/6c657e055881e5ac4216d25cd0776e76485a4b2b/src/api/Service/Exe/MidiEndpointProtocolWorker.cpp#L952-L1020

## Windows Musician Settings
MIDI Devices and Endpoints 一覧画面 (Windows MIDI Services Preview 13時点)

<a href="https://github.com/user-attachments/assets/3b02dc6d-a652-4cf5-be7c-a35864c419b5"><img width="50%" alt="Win11-MIDI2-settings" src="https://github.com/user-attachments/assets/3b02dc6d-a652-4cf5-be7c-a35864c419b5" /></a>

MIDI Devices and Endpointsの詳細表示と"midi endpoint Monitor"によるUMPダンプ出力

<a href="https://github.com/user-attachments/assets/f780fc3b-94ff-4141-a4b3-b1a278362650" target="_blank"><img width="50%" alt="Win11-MIDI2-settings-detail" src="https://github.com/user-attachments/assets/f780fc3b-94ff-4141-a4b3-b1a278362650" /></a>

## MIDI 1.0 - MIDI 2.0相互変換
midi1dumpコマンドでUMP(MIDI2.0)をMIDI1.0イベントパケットに変換されることが確認できる。

<a href="https://github.com/user-attachments/assets/bfdfce61-2365-46b7-9476-6874793833da" target="_blank"><img width="50%" alt="Win11-MIDI2-1" src="https://github.com/user-attachments/assets/bfdfce61-2365-46b7-9476-6874793833da" /></a>

MIDI1.0機器を接続し"midi endpoint Monitor"でUMPダンプするとUMP(MIDI1.0)が表示される。

<a href="https://github.com/user-attachments/assets/e2abdcea-2660-4800-94a5-20e12ce8367e" target="_blank"><img width="50%" alt="Win11-MIDI1-UMP(1)" src="https://github.com/user-attachments/assets/e2abdcea-2660-4800-94a5-20e12ce8367e" /></a>
