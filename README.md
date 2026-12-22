# LUNA PEDAL 1.1

**LUNA PEDAL**은 Windows에서 전기 기타를 연주할 수 있는 무료 멀티이펙터 프로그램입니다. 기타를 오디오 인터페이스에 연결하고, 원하는 페달을 골라 나만의 톤을 만들어 보세요.

## 주요 기능

- 오버드라이브, 디스토션, 코러스, 딜레이, 리버브 등 여러 이펙트를 원하는 순서로 배치
- `.nam` 앰프 모델 및 캐비닛 IR 불러오기
- 호환되는 NAM A2 모델의 **Full / Lite** 전환
- 노브와 LED의 위치·크기 편집, 사용자 페달 이미지 적용
- 한국어·영어 인터페이스 지원

## 다운로드 및 첫 실행

1. 이 저장소의 **Releases**에서 최신 **LUNA-PEDAL-1.1.zip**을 내려받습니다.
2. ZIP을 쓰기 권한이 있는 폴더에 **전체 압축 해제**한 뒤 `LUNA PEDAL.exe`를 실행합니다. EXE만 따로 옮기면 시작 화면 이미지나 설정 파일을 찾지 못할 수 있습니다.
3. 타이틀 화면에서 **마우스 왼쪽 버튼을 클릭하거나 Esc**를 눌러 페달 화면으로 들어갑니다.
4. 기타를 오디오 인터페이스의 **INST/Hi-Z 입력**에 연결하고, 헤드폰이나 스피커를 인터페이스에 연결합니다.
5. 오디오 설정에서 장치와 입출력 채널을 선택합니다. 인터페이스 제조사가 제공하는 **ASIO 드라이버**가 있다면 해당 드라이버를 선택하세요. 출력 볼륨을 낮춘 상태에서 체인 오른쪽의 전원 스위치를 켭니다.

## 사용자 파일과 설정

| 파일 또는 폴더 | 용도 |
|---|---|
| `settings.json` | 오디오 설정과 페달 배치를 저장합니다. 배포판을 교체하기 전에 백업해 두세요. |
| `NAM/` | 직접 준비한 `.nam` 파일을 보관할 수 있습니다. 모델은 NAM AMP에서 불러옵니다. |
| `assets/` | 시작 화면과 About 이미지가 들어 있습니다. 직접 준비한 페달 이미지를 보관하는 데도 사용할 수 있습니다. |

공개 배포판에는 타사 페달 전면 이미지, NAM 모델, Cab IR을 동봉하지 않습니다. 직접 확보한 파일을 사용할 수 있습니다.

## 소리가 나지 않거나 끊길 때

- **소리가 나지 않으면:** 기타를 꽂은 입력 채널과 앱에서 선택한 입력 채널이 같은지, 헤드폰이 연결된 출력이 선택됐는지 확인하세요. 튜너가 켜져 있다면 끄고 다시 연주해 보세요.
- **소리가 끊기면:** 오디오 버퍼 크기를 한 단계 높여 보세요. NAM을 사용하는 경우, 같은 모델이 Lite를 지원한다면 Lite로도 비교해 보세요.

## 배포 안내

LUNA PEDAL은 무료로 사용할 수 있습니다. 이 저장소에서는 **Windows x64 실행본**을 배포하며, 프로그램 소스코드는 공개하지 않습니다. macOS용 실행본은 아직 제공하지 않습니다.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# LUNA PEDAL 1.1

**LUNA PEDAL** is a free multi-effects app for electric guitar on Windows. Plug your guitar into an audio interface, choose your pedals, and build your own guitar tone.

## Key Features

- Arrange overdrive, distortion, chorus, delay, reverb, and other effects in the order you want.
- Load `.nam` amp models and cabinet impulse responses (Cab IRs).
- Switch between **Full** and **Lite** modes on compatible NAM A2 models.
- Adjust knob and LED positions and sizes, and use custom pedal images.
- Choose between English and Korean interfaces.

## Download and Quick Start

1. Go to this repository's **Releases** page and download the latest **LUNA-PEDAL-1.1.zip**.
2. **Extract the entire ZIP** to a folder you can write to, then run `LUNA PEDAL.exe`. If you move only the EXE, the app may not find its startup image or settings file.
3. On the startup screen, **left-click or press Esc** to open the pedal interface.
4. Plug your guitar into the **INST/Hi-Z input** on your audio interface, and connect your headphones or speakers to the interface.
5. In the audio settings, select your device and input and output channels. If your interface manufacturer provides an **ASIO driver**, select it. Turn down the output volume before switching on audio using the power switch at the right end of the pedal chain.

## User Files and Settings

| File or folder | Purpose |
|---|---|
| `settings.json` | Stores your audio settings and pedal layouts. Back it up before replacing your current installation. |
| `NAM/` | A place to store your own `.nam` files. Load them from the NAM AMP pedal. |
| `assets/` | Contains the startup and About images. You can also use this folder to store your own pedal images. |

The public release does not include third-party pedal faceplate images, NAM models, or Cab IRs. You can load your own files.

## Troubleshooting

- **No sound:** Make sure the selected input channel matches the jack your guitar is plugged into, and that the selected output matches where your headphones or speakers are connected. If the tuner is on, turn it off and try playing again.
- **Audio dropouts:** Increase the audio buffer size by one step. If you're using NAM and your model supports Lite mode, try switching to Lite and compare.

## Availability

LUNA PEDAL is free to use. This repository distributes the **Windows x64 build** only. The application source code is not publicly available, and there is no macOS build yet.
