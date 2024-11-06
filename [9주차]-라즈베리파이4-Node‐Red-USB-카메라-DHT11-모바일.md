# 📸 라즈베리파이와 USB 카메라를 이용한 원격 모니터링 시스템 구현

## 📑 목차
1. [개요](#--개요)
2. [시스템 구성](#--시스템-구성)
3. [구현 과정](#--구현-과정)
4. [결과 및 시연](#--결과-및-시연)
5. [후기](#--후기)

## 🎯 개요
본 프로젝트는 라즈베리파이4와 USB 카메라를 활용하여 Node-RED 기반의 원격 모니터링 시스템을 구현한 것입니다. 웹 인터페이스를 통해 실시간으로 카메라 영상을 확인할 수 있으며, 모바일 기기에서도 접속이 가능합니다.

## 🛠️ 시스템 구성
### 🔧 하드웨어 구성도

![라즈베리파이4 구조](https://github.com/user-attachments/assets/b3872f59-940c-47b9-9063-658769b855ce)

### 💻 소프트웨어 구성
- Node-RED
- fswebcam
- UFW (방화벽)
- Node-RED 패키지:
  - node-red-contrib-image-output
  - node-red-contrib-usbcamera
  - node-red-contrib-base64

## 🔨 구현 과정

### 1️⃣ USB 카메라 설치 및 테스트
1. fswebcam 설치 📥
   ```bash
   sudo apt-get install fswebcam
   ```

   ![fswebcam 설치](https://github.com/user-attachments/assets/ee92fd8d-f732-4e34-a367-dc465123d14f)

2. 카메라 테스트 📸
   ```bash
   fswebcam -d /dev/video0 test_image.jpg
   ```

   ![카메라 테스트 명령어](https://github.com/user-attachments/assets/bb9c9a59-4827-42ba-b425-061f8404f277)

   ![카메라 테스트 결과](https://github.com/user-attachments/assets/0d12bd8f-3e8e-4067-9e96-8ec20f5814cd)

### 2️⃣ Node-RED 패키지 설치
1. node-red-contrib-image-output 설치 🖼️

   ![image-output 설치](https://github.com/user-attachments/assets/96528703-4c11-4426-8df4-74f6106c54cd)

2. node-red-contrib-usbcamera 설치 📹

   ![usbcamera 설치](https://github.com/user-attachments/assets/7affa3cb-3aaf-4b9c-903f-daea5585ea8e)

3. base64 설치 🔄

   ![base64 설치](https://github.com/user-attachments/assets/7da71871-364f-4713-b104-2e4a2c14a55f)

### 3️⃣ Node-RED 플로우 구성
#### 🔄 전체 노드 구조

![노드 구조](https://github.com/user-attachments/assets/dc402c94-b3e8-43d1-b854-78f97666ca26)

#### 🎛️ 노드별 설정
1. Chart 노드 설정 📊

   ![chart 노드 설정](https://github.com/user-attachments/assets/ca46673c-e47b-49e8-af98-5a883ec69267)

2. USB Camera 노드 설정 📸

   ![usbcamera 노드 설정](https://github.com/user-attachments/assets/bbf34a8f-bb37-442f-bbbb-57cd4ee25d0f)

3. Image 노드 설정 🖼️

   ![image 노드 설정](https://github.com/user-attachments/assets/d1767eb0-fe7f-4fdd-89b4-6ccb74bb7bf1)

4. Template 노드 설정 📝
   - 닫는 중괄호 Template

     ![template 노드 설정1](https://github.com/user-attachments/assets/56b120f6-b89b-420b-89cc-9b9f627139eb)
   - HTML Template

     ![template 노드 설정2](https://github.com/user-attachments/assets/cad9d570-b0ba-4cf1-a66b-c12360b110ac)

### 4️⃣ 원격 접속 설정
1. UFW 방화벽 설치 🛡️
   ```bash
   sudo apt-get install ufw
   ```

   ![ufw 설치](https://github.com/user-attachments/assets/92707217-5a5b-447c-80f1-a86e7503046e)

2. 방화벽 설정 🔒

   ![방화벽 설정](https://github.com/user-attachments/assets/af1e6ed9-2c82-429a-a083-76e8960a72b1)

## 📱 결과 및 시연

### 💻 웹 인터페이스 실행 결과

![노드레드 실행 결과](https://github.com/user-attachments/assets/ed46f370-4f78-47e7-9d9c-7b1de01276ec)

### 📱 모바일 접속 및 테스트
1. 모바일 핫스팟 연결 📶

   ![모바일 핫스팟 연결](https://github.com/user-attachments/assets/8bedad7b-4572-4ca0-8f1a-22edf3e6333b)

2. 모바일 실행 결과 ✨

   ![모바일 실행 결과](https://github.com/user-attachments/assets/2144470a-d5fe-4a07-a95d-2915450def27)

## ✨ 후기
본 프로젝트를 통해 라즈베리파이와 USB 카메라를 이용한 원격 모니터링 시스템을 성공적으로 구현하였습니다. Node-RED의 직관적인 인터페이스와 다양한 노드를 활용하여 효율적인 모니터링 시스템을 구축할 수 있었으며, 모바일 접속도 가능하여 실용성을 높였습니다. 🎉