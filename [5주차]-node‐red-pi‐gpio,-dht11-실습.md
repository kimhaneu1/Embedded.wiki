## 실습 환경

```
sudo apt-get update
sudo apt-get upgrade
```
> 먼저 운영체제를 업그레이드 해준다.

git clone https://github.com/adafruit/Adafruit_Python_DHT.git 으로 라이브러리 설치 (홈 디렉터리에 설치)

1. ls 명령어로 설치한 라이브러리 폴더 이름을 클릭!
2. ```cd Adafruit_Python_DHT``` 입력해서 해당 폴더로 이동
3. ```sudo python setup.py install``` 명령어 실행

- 다시 home 으로 이동해서 ```sudo apt-get install –y libgpiod-dev``` 명령어로 libgpiod 설치
- libgpiod는 파이썬 패키지가 아니라 시스템 패키지로 설치해야 하는 라이브러리 입니다.
- 라즈베리 파이의 패키지 관리 도구인 apt를 사용해야 합니다.

```
sudo pip3 install adafruit-circuitpython-dht
```
> 이 명령어는 dht11 실습을 위한 파이썬 라이브러리를 설치하는건데, 사용하니까 다음과 같은 오류가 떴다.

#### 오류 메세지

> 오류
```
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
```
- 가상환경을 사용하지 않은 상태일때, 가상환경을 먼저 생성했다.

> 가상환경 생성

```
python3 -m venv ~/dht11_env
```

> 가상환경 활성화

```
source ~/dht11_env/bin/activate
```

- python 가상환경을 사용해서 가상환경내에서 라이브러리를 깔았다.

```
pip3 install adafruit-circuitpython-dht
```

> sudo를 빼고 이렇게 입력했더니 다운로드 성공.

<br>
이제 adafruit를 import해서 파이썬에서 dht11 데이터를 받을수있다.
<br>

### 코드

```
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

### 하드웨어 연결

<img width="400" alt="07" src="https://github.com/user-attachments/assets/ee6e8f65-749a-4f61-a98b-5f07ee1ef3df">

- 온습도 센서 VCC : 1번 핀 (3.3v) - 3.3v 전압 핀

- 온습도 센서 GND : 6번 핀 (Ground) - ground

- 온습도 센서 DAT : GPIO 4 (7번핀)

### 결과화면

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9c8c7628-0970-463f-a130-a89b4f5c3c66">

- 모듈은 잘 불러오는데 dht11 센서의 연결이 잘못됬는지 확인하라는 경고창이 뜬다. 센서가 불량인것같다.


***

<img width="378" alt="01" src="https://github.com/user-attachments/assets/54c082f3-f4be-4756-9909-9a92717752fc">
<img width="317" alt="02" src="https://github.com/user-attachments/assets/40a4a196-58d1-4baa-8fd6-c52866739317">
<img width="531" alt="03" src="https://github.com/user-attachments/assets/af3b19af-3679-4288-ad1c-8a6e8b100b86">
<img width="328" alt="04" src="https://github.com/user-attachments/assets/28cc08da-5744-44ae-92b8-0bff6281d144">
<img width="407" alt="05" src="https://github.com/user-attachments/assets/77673ef1-aa00-43b2-81a9-8fe732092e4d">
<img width="374" alt="06" src="https://github.com/user-attachments/assets/9c733155-d0bd-4c7c-9ef2-031d2a4b577b">
<img width="389" alt="07" src="https://github.com/user-attachments/assets/5b5eaf5f-d8a5-48ff-8037-1ba416b95d4d">
<img width="202" alt="08" src="https://github.com/user-attachments/assets/c0e470ac-a772-47ab-8f7f-5e2b5b0f5f2e">
<img width="210" alt="09" src="https://github.com/user-attachments/assets/db58a68e-57f6-4735-8fc7-c42b15396a0e">
<img width="218" alt="10" src="https://github.com/user-attachments/assets/513b1de4-10dd-43ba-8dad-640b77b16144">
<img width="327" alt="11" src="https://github.com/user-attachments/assets/0cc90a07-a5bb-4050-a644-6b8f7792518a">
<img width="327" alt="12" src="https://github.com/user-attachments/assets/d6c9625d-f009-4aac-a1ee-f87d60b95ba3">
<img width="330" alt="13" src="https://github.com/user-attachments/assets/8246884d-8e9b-4bdb-bf19-61c75e82f912">
<img width="414" alt="14" src="https://github.com/user-attachments/assets/5eb3ff6b-06bb-4d32-839c-087ef0b0efb3">
