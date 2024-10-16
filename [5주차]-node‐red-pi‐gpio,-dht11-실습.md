# 🌡️ DHT11 센서 및 Node-RED GPIO 실습 보고서

## 목차
1. [소개](#소개)
2. [DHT11 온습도 센서 실습](#dht11-온습도-센서-실습)
   1. [실습 환경 구성](#1-실습-환경-구성)
   2. [하드웨어 연결](#2-하드웨어-연결)
   3. [소프트웨어 구현](#3-소프트웨어-구현)
   4. [실행 결과](#4-실행-결과)
   5. [문제점 및 개선 방안](#5-문제점-및-개선-방안)
   6. [문제해결](#6-문제해결)
3. [Node-RED GPIO 실습](#node-red-gpio-실습)
   1. [Node-RED 설치 및 설정](#1-node-red-설치-및-설정)
   2. [GPIO 제어 노드 설치](#2-gpio-제어-노드-설치)
   3. [플로우 구성 및 테스트](#3-플로우-구성-및-테스트)
   4. [결과 및 시연](#4-결과-및-시연)
4. [결론](#결론)

## 소개

### DHT11 센서 🌡️💧

DHT11은 저비용, 저전력의 디지털 온습도 센서입니다. 이 센서는 주변 환경의 온도와 상대습도를 측정하여 디지털 신호로 출력합니다.

주요 특징:
- 측정 범위: 온도 0-50°C, 습도 20-90% RH
- 정확도: 온도 ±2°C, 습도 ±5% RH
- 분해능: 온도 1°C, 습도 1% RH
- 응답 시간: 6초 이내

DHT11은 IoT 프로젝트, 홈 오토메이션, 기상 관측 등 다양한 분야에서 활용됩니다.

### Node-RED 🔴

Node-RED는 IBM에서 개발한 오픈소스 프로그래밍 도구로, 하드웨어 장치, API 및 온라인 서비스를 연결하는 플로우 기반의 개발 환경을 제공합니다.

주요 특징:
- 브라우저 기반 플로우 에디터
- 노드 기반 프로그래밍
- JSON 형식의 플로우 저장
- 확장 가능한 노드 라이브러리

Node-RED는 IoT 디바이스 제어, 데이터 수집 및 분석, API 통합 등 다양한 용도로 사용됩니다.

## DHT11 온습도 센서 실습

### 1. 실습 환경 구성

#### 1.1 운영체제 업그레이드

실습 전 운영체제를 최신 상태로 업그레이드했습니다:

```bash
sudo apt-get update
sudo apt-get upgrade
```

#### 1.2 라이브러리 설치

##### Adafruit Python DHT 라이브러리 설치
1. 홈 디렉토리에서 라이브러리 클론:
   ```bash
   git clone https://github.com/adafruit/Adafruit_Python_DHT.git
   ```
   ![Adafruit Python DHT 클론](https://github.com/user-attachments/assets/0cc90a07-a5bb-4050-a644-6b8f7792518a)

2. 설치 스크립트 실행:
   ```bash
   cd Adafruit_Python_DHT
   sudo python setup.py install
   ```

##### libgpiod 설치
```bash
sudo apt-get install -y libgpiod-dev
```

##### Adafruit CircuitPython DHT 라이브러리 설치
초기 설치 시도 중 오류 발생:
![설치 오류](https://github.com/user-attachments/assets/d6c9625d-f009-4aac-a1ee-f87d60b95ba3)

**해결책**: 가상 환경 사용 🔧

1. 가상 환경 생성 및 활성화:
   ```bash
   python3 -m venv ~/dht11_env
   source ~/dht11_env/bin/activate
   ```

2. 라이브러리 설치:
   ```bash
   pip3 install adafruit-circuitpython-dht
   ```
   ![라이브러리 설치 성공](https://github.com/user-attachments/assets/8246884d-8e9b-4bdb-bf19-61c75e82f912)

### 2. 하드웨어 연결

DHT11 센서와 라즈베리 파이 연결 구성:

- 센서 VCC: 1번 핀 (3.3V)
- 센서 GND: 6번 핀 (Ground)
- 센서 DAT: 7번 핀 (GPIO 4)

![하드웨어 연결](https://github.com/user-attachments/assets/ee6e8f65-749a-4f61-a98b-5f07ee1ef3df)

### 3. 소프트웨어 구현

DHT11 센서 데이터 읽기 Python 코드:

```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)

temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity

print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))

time.sleep(2.0)
```

![코드 실행](https://github.com/user-attachments/assets/5eb3ff6b-06bb-4d32-839c-087ef0b0efb3)

### 4. 실행 결과

![실행 결과](https://github.com/user-attachments/assets/9c8c7628-0970-463f-a130-a89b4f5c3c66)

### 5. 문제점 및 개선 방안

실행 결과, 모듈은 정상적으로 불러왔으나 DHT11 센서의 연결에 문제가 있었습니다. 개선 방안:

1. 센서 연결 상태 재확인 🔌
2. 다른 GPIO 핀으로 변경 시도
3. 센서 교체 고려

### 6. 문제해결

가상환경을 삭제하고 재설치하여 문제를 해결했습니다:

![문제 해결](https://github.com/user-attachments/assets/947b07a5-7e78-422a-8ac9-c4715642e955)

## Node-RED GPIO 실습

### 1. Node-RED 설치 및 설정

최신 Node.js와 Node-RED 설치:

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

![Node-RED 설치](https://github.com/user-attachments/assets/40a4a196-58d1-4baa-8fd6-c52866739317)

- Node.js v20.18.0
- npm 10.8.2
- Node-RED 4.0.5 설치 완료

Node-RED 실행:

![Node-RED 실행](https://github.com/user-attachments/assets/af3b19af-3679-4288-ad1c-8a6e8b100b86)

### 2. GPIO 제어 노드 설치

1. pi-gpio 라이브러리 설치:

![pi-gpio 설치](https://github.com/user-attachments/assets/28cc08da-5744-44ae-92b8-0bff6281d144)

2. Node-RED 팔레트에서 iiot2k/node-red-gpiox 설치:

![node-red-gpiox 설치](https://github.com/user-attachments/assets/77673ef1-aa00-43b2-81a9-8fe732092e4d)

### 3. 플로우 구성 및 테스트

1. Injection 노드 설정 (Boolean 타입, 0/1 신호):

![Injection 노드 설정](https://github.com/user-attachments/assets/9c733155-d0bd-4c7c-9ef2-031d2a4b577b)

2. GPIO 핀 설정:

![GPIO 핀 설정](https://github.com/user-attachments/assets/5b5eaf5f-d8a5-48ff-8037-1ba416b95d4d)

3. 플로우 설정 완료:

![플로우 설정](https://github.com/user-attachments/assets/75a88bbb-7a6e-42cc-b649-c878ae093e0c)

![플로우 설정 상세](https://github.com/user-attachments/assets/0afbcf0e-184b-4361-a9a1-c6b61b8cdba3)

### 4. 결과 및 시연

- 1 (ON) 신호 주입 시:

![ON 상태](https://github.com/user-attachments/assets/db58a68e-57f6-4735-8fc7-c42b15396a0e)

- 0 (OFF) 신호 주입 시:

![OFF 상태](https://github.com/user-attachments/assets/513b1de4-10dd-43ba-8dad-640b77b16144)

시연 영상:

https://github.com/user-attachments/assets/93fa92cf-b8e4-4ffe-a73e-04238af8a35e

*** 
<details>
  <summary> 🔥후기🔥 </summary>  
본 실습을 통해 DHT11 온습도 센서의 사용법과 Node-RED를 이용한 GPIO 제어 방법을 성공적으로 학습했습니다. 초기에 발생한 문제들은 적절한 문제해결 과정을 통해 극복되었으며, 최종적으로 원하는 결과를 얻을 수 있었습니다. 앞으로 이를 바탕으로 더 복잡한 센서 데이터 수집 및 제어 시스템을 구축할 수 있을 것으로 기대됩니다. </details>

