# Raspberry Pi GPIO 및 통신 프로토콜

## 목차
0. [전기 전자 이론](#전기-전자-이론)
1. [GPIO (General Purpose Input/Output)](#1-gpio-general-purpose-inputoutput)
2. [플로팅(Floating) 현상](#2-플로팅floating-현상)
3. [풀업 저항 (Pull-up Resistor)](#3-풀업-저항-pull-up-resistor)
4. [풀다운 저항 (Pull-down Resistor)](#4-풀다운-저항-pull-down-resistor)
5. [통신 프로토콜](#5-통신-프로토콜)
6. [PCIe (Peripheral Component Interconnect Express)](#6-pcie-peripheral-component-interconnect-express)
7. [결론](#결론)

## 전기 전자 이론

### 전압과 전류

<img width="500" alt="image" src="https://github.com/user-attachments/assets/144c050f-e005-4bbb-8080-daf03c89b299">

- 전압: 전기를 공급하기 위해 사용되는 전기적 차이 [단위: 볼트(V)]
- 전류: 흐르는 전기의 양을 나타내고 전압에 의해 유도됨 [단위: 암페어(A)]

### 옴의 법칙

<img width="179" alt="image" src="https://github.com/user-attachments/assets/43b74ae4-7013-42d8-8450-d01f3a978f7c">

- 전압은 전류와 저항을 곱한 값이다. (전류가 증가하면 전압도 증가함)
- 전류는 저항과 반비례한다. (저항이 증가하면 전류가 감소함)
- 저항은 전압과 비례한다. (저항이 증가하면 전압도 증가함)

### 아날로그와 디지털신호

<img width="490" alt="image" src="https://github.com/user-attachments/assets/8748200a-b6a9-4034-b517-a2980ddad8d8">

- 아날로그 신호: 연속적인 값으로 표현되는 신호, 실제 환경에서 얻은 데이터를 처리
- 디지털 신호: 이산적인 값으로 표현되는 신호로 0과 1로 구성된 bit형태로 정보 전달, 컴퓨터 휴대폰 데이터를 처리하는데 사용

### 직류(DC)와 교류(AC)

<img width="429" alt="image" src="https://github.com/user-attachments/assets/2f481c18-bdc2-4b06-9bfa-9a7b808b6859">

- 직류(Direct Current): 전압의 크기와 방향이 일정하게 유지되는 전류의 형태. 건전지 배터리에 해당. 라즈베리파이에서 사용하는 전류 또는 직류
- 교류(Alternating Current): 시간에 따라 전압의 크기와 방향이 주기적으로 변하는 전류의 형태. 가정에서 사용하는 전기가 교류이고 단상 220V 60Hz이다.

### AC와 DC의 차이 및 사용 이유

1. 왜 AC(교류)를 사용하는가?
- **전력 손실 문제**: 낮은 전압으로 전력을 전송하면 전선에서 손실이 큽니다. 이를 줄이기 위해 높은 전압으로 전송.
- **교류의 장점**: 변압기를 사용해 전압을 쉽게 조절 가능. 송전할 때는 전압을 높이고, 가정에선 낮은 전압으로 변환하여 안전하게 사용.

2. 왜 DC(직류)는 가정에서 많이 쓰이는가?
- **전자기기 사용**: 컴퓨터, 스마트폰, TV 등의 전자기기는 직류로 작동. 가정에 들어오는 AC 전원을 DC로 변환하여 사용함.

3. 왜 AC로 나누어서 쓰는가?
- **전력 전송 효율성**: AC로 높은 전압을 이용해 전력을 멀리 전송한 후, 가정 내에서 낮은 전압으로 변환해 사용.
- **변환 용이성**: AC는 변압기를 통해 전압을 쉽게 조정할 수 있음.

결론적으로, **AC는 전력 전송에서 효율적**이며, **DC는 가정 내 전자기기에 적합한 전원**을 제공합니다.

## 1. GPIO (General Purpose Input/Output)

<img width=500px src="https://github.com/user-attachments/assets/72de21d2-6dfb-4a9f-8edd-4dede41d921a">

GPIO는 Raspberry Pi의 핵심 기능으로, 다양한 전자 장치와의 상호작용을 가능하게 합니다.

### GPIO 핀의 주요 기능:
- **입력**: 스위치 등 외부 장치로부터 신호 수신
- **출력**: LED 같은 장치 제어
- **PWM**: 서보 모터와 같은 장치의 속도 및 위치 제어

### GPIO 제어 방식:
- Python의 RPi.GPIO 라이브러리 사용
- C/C++, Scratch, Node.js 등 다양한 언어로 제어 가능

### 구조도

<img width="424" alt="image" src="https://github.com/user-attachments/assets/7235ea72-19e8-4734-82f5-b2ec07a47256">

### 예제 코드

<img width="600" alt="image" src="https://github.com/user-attachments/assets/0b016e30-e40d-4233-a787-149e1809ca37">

### 실행 결과

<img width="600" alt="image" src="https://github.com/user-attachments/assets/ce9c1026-876f-42e7-9026-2424493f01fc">


## 2. 플로팅(Floating) 현상

택트(Tact) 스위치를 GPIO에 직접 연결할 때 발생하는 문제입니다. 스위치의 상태(on/off)와 관계없이 입력값이 불안정해지는 현상을 말합니다.

### 원인:
- 스위치가 열려있을 때, 입력 핀이 HIGH와 LOW 사이의 불안정한 상태에 놓임
- 이로 인해 잘못된 신호 감지 가능성 증가

## 3. 풀업 저항 (Pull-up Resistor)

<img width="322" alt="image" src="https://github.com/user-attachments/assets/7a56e222-096d-4395-97a3-6936885685f5">


풀업 저항은 전원(VCC)과 입력 핀 사이에 연결되어 플로팅 현상을 방지합니다.

### 동작 원리:
1. **스위치 OFF (열림)**:
   - 전류: VCC → 저항 → 입력 핀
   - 입력 핀 상태: HIGH (1)

2. **스위치 ON (닫힘)**:
   - 전류: 저항 → 스위치 → GND
   - 입력 핀 상태: LOW (0)

### 특징:
- Raspberry Pi는 내부 풀업 저항을 소프트웨어로 활성화 가능
- 외부 풀업 저항 사용 시 더 안정적인 동작 가능

### 구조도

<img width="374" alt="image" src="https://github.com/user-attachments/assets/c5675ac3-a760-4829-9877-50a745ffc630">

### 예제 코드

<img width="600" alt="image" src="https://github.com/user-attachments/assets/801669bd-aa33-4bfe-9b83-b704eddeed9f">

### 실행 결과

https://github.com/user-attachments/assets/15a1d4c4-8b6f-48b9-b731-2cc45f4002ea

## 4. 풀다운 저항 (Pull-down Resistor)

풀다운 저항은 입력 핀과 접지(GND) 사이에 연결되어 플로팅 현상을 방지합니다.

### 동작 원리:
1. **스위치 OFF (열림)**:
   - 전류: 입력 핀 → 저항 → GND
   - 입력 핀 상태: LOW (0)

2. **스위치 ON (닫힘)**:
   - 전류: VCC → 스위치 → 입력 핀
   - 입력 핀 상태: HIGH (1)

### 구조도

<img width="371" alt="image" src="https://github.com/user-attachments/assets/3f62e2cc-958d-4e43-babb-7e67baa290c3">

### 예제 코드

<img width="600" alt="image" src="https://github.com/user-attachments/assets/5f9f9f56-47e2-4a1b-ab0e-2f5787b581a0">

### 실행 결과

https://github.com/user-attachments/assets/957896aa-0411-40e7-aebc-5ea38d5188fd


## 5. 통신 프로토콜

Raspberry Pi는 다양한 통신 프로토콜을 지원하여 외부 장치와의 데이터 교환을 가능하게 합니다.

### I2C (Inter-Integrated Circuit)
- **특징**: 마스터-슬레이브 방식의 양방향 통신
- **핀**: SDA (데이터), SCL (클럭)
- **속도**: 기본 100kHz, 최대 3.4MHz
- **활용**: 온도 센서, RTC, LCD 디스플레이 등

### SPI (Serial Peripheral Interface)
- **특징**: 마스터-슬레이브 방식의 동기식 통신
- **핀**: MOSI, MISO, SCK, CS
- **속도**: MHz 단위의 빠른 데이터 전송
- **활용**: 고해상도 디스플레이, SD 카드, DAC 등

### UART (Universal Asynchronous Receiver-Transmitter)
- **특징**: 비동기식 직렬 통신
- **핀**: TX (전송), RX (수신)
- **활용**: 시리얼 콘솔, GPS 모듈, 블루투스 모듈

### 비교:
| 프로토콜 | 속도 | 복잡성 | 필요 핀 수 |
|----------|------|--------|------------|
| SPI      | 빠름 | 높음   | 4+         |
| I2C      | 중간 | 중간   | 2          |
| UART     | 느림 | 낮음   | 2          |

## 6. PCIe (Peripheral Component Interconnect Express)

- 고속 데이터 전송을 위한 직렬 통신 인터페이스
- Raspberry Pi 4 및 그 이상의 모델에서 PCIe 레인 제공
- Raspberry Pi Compute Module 4 (CM4)에서 PCIe 2.0 x1 레인 사용 가능 (최대 5Gbps)

***
<details>
  <summary> 🔥후기🔥 </summary>  
라즈베리파이를 GPIO, 풀업 저항, 풀다운 저항같은 다양한 기능으로 LED를 켜기 위해 브레드보드에 회로연결을 해보았다. 코드도 엄청 간단한데 새로운 실습이라 재미있었고 보고서를 쓰기위해 이론들을 공부하면서 여러 현상과 다양한 통신 프로토콜이 폭넓은 하드웨어 제어와 통신을 가능하게 하는것을 알게 되었다. 
</details>

