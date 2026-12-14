# 안녕하세요, 꿈이 메이커인 사람입니다. 👋

**3D Design · PCB · Embedded · Software · Fabrication**

---

### Maker — 만드는 사람

저에게 'Maker'는 단순히 무언가를 만드는 사람이 아닙니다.

기본 원리를 이해하고, 그것들을 엮어 하나의 창작물을 만들고,
그 창작물을 다시 섞어 또 새로운 것을 만들어내는 사람.
이것이 제가 정의하는 Maker입니다.

주 무대는 회로·PCB·설계지만, 형태에 얽매이지 않습니다.
손에 잡히는 물건이든, 온라인이나 가상에 존재하는 것이든 —
만들 수 있는 것이라면 무엇이든 만듭니다.

이 방식은 작업실에만 머물지 않습니다. 요리에도, 일상에도 적용됩니다.
'만든다'는 행위 자체에서 행복을 느끼고, 그래서 계속 만듭니다.

---

### 뿌리, 그리고 가지

어릴 적 아이언맨과 트랜스포머 — 철이 부딪히고 불꽃이 튀는 그 장면들이
"나도 저런 걸 만들고 싶다"는 마음에 불을 붙였습니다.
그 끌림을 따라 로봇공학을 전공했습니다.

하지만 로봇공학은 출발점이지 울타리가 아닙니다.
공학에는 분야의 경계가 있어도, 그 밑에 흐르는 원리는 하나로 통한다고 믿습니다.
원리를 이해하고 활용할 수 있다면, 어디로든 뿌리와 줄기를 뻗어 닿을 수 있습니다.

---

### 다루는 것

- **설계** — Altium Designer / KiCAD (PCB), Fusion / SolidWorks (3D)
- **임베디드** — Arduino, Raspberry Pi, ESP32, STM32, Jetson
- **소프트웨어** — C, C++, C#, Python, JS
- **제작** — 수작업 (공구, Soldering)

---

### 대표 작업

설계부터 PCB, 펌웨어까지 직접 진행한 작업들을 분류별로 모았습니다.
(🔒 표시는 비공개 저장소이고, 보안상의 이유로 업로드되지 않은 프로젝트도 있습니다.)

#### ⚡ 모터 드라이버 시리즈 — 로터·스테이터 듀얼 모터 구동
24V 시제품부터 48V 4층 → 2층 → KiCad 통합 보드, 그리고 STM32 제어부까지 이어지는 한 줄기 프로젝트입니다.

| 순서 | 프로젝트 | 내용 | 툴 |
|:---:|---|---|---|
| 1 | [24V Dual Motor Driver](https://github.com/YouYCJS/Personal-24V-SinglePhase-DualMotorDriver) | ESP32-S3 + BTS7960, 첫 듀얼 드라이버 | Altium |
| 2 | [48V Dual Motor Driver (V1)](https://github.com/YouYCJS/Personal-48V-SinglePhase-DualMotorDriver) | ESP32 컨트롤 보드 + 4층 파워 보드, 부품 스펙업 | Altium |
| 3 | [48V Dual Motor Driver V2](https://github.com/YouYCJS/Personal-48V-SinglePhase-DualMotorDriver-V2) | 제조 공정 제약으로 2층 재설계 | Altium |
| 4 | [48V Dual Motor Driver V3](https://github.com/YouYCJS/Personal-48V-SinglePhase-DualMotorDriver-V3) | 로터·스테이터 한 장 통합, 하드웨어 보호회로 | KiCad |
| 5 | [Nucleo Carrier V1](https://github.com/YouYCJS/Personal-MotorDriver-NucleoCarrier-V1) | STM32H755 Nucleo 제어보드 | KiCad |
| 6 | [Motor Firmware STM32H755](https://github.com/YouYCJS/Personal-MotorDriver-Firmware-STM32H755) | ESP32 → STM32 듀얼코어 펌웨어 이식 | C · Python |

#### 🔌 PCB 설계 — 센서 · 의뢰 · 로봇 보드

| 프로젝트 | 내용 | 툴 |
|---|---|---|
| [8-Sensor Monitoring Board](https://github.com/YouYCJS/RnD-8Sensor-AssembleBoard-ArduinoMEGA) | 대기질·기상 센서 8종 통합 Arduino Mega 쉴드 | Altium |
| [AirSen Mist Diffuser](https://github.com/YouYCJS/RnD-AirSen-mist-diffuser) | PIR 감지 자동 분무 충전식 장치 | Altium |
| [Line-Tracing Robot Mainboard](https://github.com/YouYCJS/Personal-IRsensorLinetracing-Robot-body) | RP2040 + TB6612 섀시 일체형 보드 | Altium |
| [IR Walking Robot Controller](https://github.com/YouYCJS/Request-IRSensor-L293D-MotorKit) | IR 센서 + L293D 보행 로봇 보드 (의뢰) | Altium |
| [IR Line-Tracing Car Controller](https://github.com/YouYCJS/Request-IRSensor-L293D-MotorKit2) | IR 센서 + L293D 자율주행 카 보드 (의뢰) | Altium |
| [Bluetooth RC Motor Controller](https://github.com/YouYCJS/Request-Bluetooth-RC-L293D-ArduinoUNO) | HC-06 + L293D 무선 조종 회로, 첫 PCB (의뢰) | Altium |

#### 🧠 임베디드 · 로봇 코드

| 프로젝트 | 내용 | 언어 |
|---|---|---|
| [STM32F103 Practice](https://github.com/YouYCJS/RnD-STM32F103-Practice) | 레지스터 PWM·데드타임, PWM 동기 ADC, 하드웨어 차단, FreeRTOS | C |
| 🔒 Arduino OneShot Keyboard | 버튼 하나로 링크·앱 실행하는 HID 매크로 키패드 | C++ |
| 🔒 Dobot Demo Code | Pixy2 비전 + 4축 로봇 암 색상 분류 | C++ |

#### 💻 소프트웨어

| 프로젝트 | 내용 | 언어 |
|---|---|---|
| [Auto Shutdown Timer](https://github.com/YouYCJS/Personal-AutoShutdownTimer) | PC 예약 종료·재시작·절전 타이머 | Python |
| [Palworld Mods](https://github.com/YouYCJS/Personal-Palworld-Mods) | 팰월드 UE4SS 모드 — 팰 상자 IV 자동 표시, 지도 안개 걷기 | Lua |

**분류별로 모아 보기:**
[PCB](https://github.com/YouYCJS?tab=repositories&q=topic%3Apcb) ·
[모터 드라이버](https://github.com/YouYCJS?tab=repositories&q=topic%3Amotor-driver) ·
[KiCad](https://github.com/YouYCJS?tab=repositories&q=topic%3Akicad) ·
[Altium](https://github.com/YouYCJS?tab=repositories&q=topic%3Aaltium) ·
[STM32](https://github.com/YouYCJS?tab=repositories&q=topic%3Astm32) ·
[ESP32](https://github.com/YouYCJS?tab=repositories&q=topic%3Aesp32) ·
[Arduino](https://github.com/YouYCJS?tab=repositories&q=topic%3Aarduino) ·
[Python](https://github.com/YouYCJS?tab=repositories&q=topic%3Apython) ·
[게임 모드](https://github.com/YouYCJS?tab=repositories&q=topic%3Agame-mod)

---

📫 yyc7359921@naver.com
