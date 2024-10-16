# DHT11 온습도 센서 실습 보고서

## 1. 실습 환경 구성

### 1.1 운영체제 업그레이드

실습에 앞서 운영체제를 최신 상태로 업그레이드합니다.

```bash
sudo apt-get update
sudo apt-get upgrade
```

### 1.2 라이브러리 설치

#### Adafruit Python DHT 라이브러리 설치
1. 홈 디렉토리에서 다음 명령어를 실행하여 라이브러리를 클론합니다.
   ```bash
   git clone https://github.com/adafruit/Adafruit_Python_DHT.git
   ```
<img width="600" alt="11" src="https://github.com/user-attachments/assets/0cc90a07-a5bb-4050-a644-6b8f7792518a">


2. 설치된 라이브러리 폴더로 이동합니다.
   ```bash
   cd Adafruit_Python_DHT
   ```
3. 설치 스크립트를 실행합니다.
   ```bash
   sudo python setup.py install
   ```

#### libgpiod 설치
libgpiod는 시스템 패키지로 설치해야 하는 라이브러리입니다. 홈 디렉토리로 이동 후 다음 명령어를 실행합니다.
```bash
sudo apt-get install -y libgpiod-dev
```

#### Adafruit CircuitPython DHT 라이브러리 설치
DHT11 센서 사용을 위한 Python 라이브러리를 설치합니다.

<img width="600" alt="12" src="https://github.com/user-attachments/assets/d6c9625d-f009-4aac-a1ee-f87d60b95ba3">

> 오류 메세지 해석: 해당 Python 환경이직접 패키지를 설치하거나 수정할 수 없음.

- 그래서 가상환경을 썼다.

1. 가상 환경 생성 및 활성화
   ```bash
   python3 -m venv ~/dht11_env
   source ~/dht11_env/bin/activate
   ```

2. 라이브러리 설치
   ```bash
   pip3 install adafruit-circuitpython-dht
   ```
<img width="600" alt="13" src="https://github.com/user-attachments/assets/8246884d-8e9b-4bdb-bf19-61c75e82f912">

## 2. 하드웨어 연결

DHT11 센서와 라즈베리 파이를 다음과 같이 연결합니다:

- 센서 VCC: 1번 핀 (3.3V)
- 센서 GND: 6번 핀 (Ground)
- 센서 DAT: 7번 핀 (GPIO 4)

<img width="400" alt="07" src="https://github.com/user-attachments/assets/ee6e8f65-749a-4f61-a98b-5f07ee1ef3df">

## 3. 소프트웨어 구현

다음 Python 코드를 사용하여 DHT11 센서에서 데이터를 읽어옵니다.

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

<img width="600" alt="14" src="https://github.com/user-attachments/assets/5eb3ff6b-06bb-4d32-839c-087ef0b0efb3">

## 4. 실행 결과

코드 실행 시 다음과 같은 결과 화면이 출력되었습니다:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9c8c7628-0970-463f-a130-a89b4f5c3c66">

## 5. 문제점 및 개선 방안

실행 결과, 모듈은 정상적으로 불러왔으나 DHT11 센서의 연결에 문제가 있는 것으로 보입니다. 다음과 같은 개선 방안을 제시합니다:

1. 센서 연결 상태 재확인
2. 다른 GPIO 핀으로 변경 시도
3. 센서 교체 고려

## 6. 문제해결

<img width="600" alt="18" src="https://github.com/user-attachments/assets/947b07a5-7e78-422a-8ac9-c4715642e955">

- 아무래도 문제점을 찾지 못해서 가상환경를 지우고 재설치하는 명령어를 입력했습니다.
- 간단하게 해결이 되서 좋았습니다.

* * *
# node‐red gpio 실습 보고서

<img width="600" alt="01" src="https://github.com/user-attachments/assets/54c082f3-f4be-4756-9909-9a92717752fc">

```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```
- 이 명령어로 최신 nodejs와 node-red를 다운받았다. [참고자료](https://github.com/sunbang123/embedded/wiki/Start-Node%E2%80%90RED-GPIO-&-dht11-in-Raspberrypi5#%EC%84%A4%EC%B9%98-%EB%AA%85%EB%A0%B9%EC%96%B4)

<img width="600" alt="02" src="https://github.com/user-attachments/assets/40a4a196-58d1-4baa-8fd6-c52866739317">

- node v20.18.0, npm 10.8.2, node-red 4.0.5 다운로드됨.

<img width="800" alt="03" src="https://github.com/user-attachments/assets/af3b19af-3679-4288-ad1c-8a6e8b100b86">

- node-red 명령어를 입력해서 서버내부에서 실행함! "http://127.0.0.1:1888/" 으로 접근해서 노드레드 엶.

<img width="600" alt="04" src="https://github.com/user-attachments/assets/28cc08da-5744-44ae-92b8-0bff6281d144">

- ~/.node-red 폴더로 이동해서 라이브러리인 pi-gpio 설치함. 
- node_modules폴더 안에 node-red-node-pi-gpio라는 폴더가 설치된걸 보고 설치됬는지 확인

<img width="600" alt="05" src="https://github.com/user-attachments/assets/77673ef1-aa00-43b2-81a9-8fe732092e4d">

- node-red pallete에서 iiot2k/node-red-gpiox를 설치함. 그럼 이제 gpio 제어 노드사용할수있음~

<img width="500" alt="06" src="https://github.com/user-attachments/assets/9c733155-d0bd-4c7c-9ef2-031d2a4b577b">

- boolean 타입으로 0 1 신호를 줌. 왜? LED전기 신호로 전구를 껐다켰다하려고.

<img width="500" alt="07" src="https://github.com/user-attachments/assets/5b5eaf5f-d8a5-48ff-8037-1ba416b95d4d">

- gpio pin 노드하고 gpio output을 같게 해줌.

<img width="350" alt="08" src="https://github.com/user-attachments/assets/c0e470ac-a772-47ab-8f7f-5e2b5b0f5f2e">

- 노란색 ok 신호가 뜨면 설치가 잘 된것!

<img width="350" alt="09" src="https://github.com/user-attachments/assets/db58a68e-57f6-4735-8fc7-c42b15396a0e">

- 1 injection을 주면 pin true, redlight는 1신호가 들어감

<img width="350" alt="10" src="https://github.com/user-attachments/assets/513b1de4-10dd-43ba-8dad-640b77b16144">

- 0 injection을 주면 pin false, redlight는 0신호가 들어감

#### 플로우 설정(가독성을 위해 redlight 이름설정 안함)

<img width="507" alt="19" src="https://github.com/user-attachments/assets/75a88bbb-7a6e-42cc-b649-c878ae093e0c">
<img width="488" alt="20" src="https://github.com/user-attachments/assets/0afbcf0e-184b-4361-a9a1-c6b61b8cdba3">

https://github.com/user-attachments/assets/93fa92cf-b8e4-4ffe-a73e-04238af8a35e
> 결과영상