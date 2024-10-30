# 🌡️ 라즈베리파이 4를 활용한 DHT11 온습도 모니터링 시스템 구현

## 📑 목차
1. [개요](#1-개요)
2. [시스템 구성](#2-시스템-구성)
3. [Node-RED 구현](#3-node-red-구현)
4. [구현 결과](#4-구현-결과)
5. [후기](#5-후기)

## 1. 개요
### 1.1 프로젝트 소개 📝
본 프로젝트는 라즈베리파이 4와 DHT11 센서를 활용하여 Node-RED 기반의 실시간 온습도 모니터링 시스템을 구현한 내용을 다룹니다.

### 1.2 프로젝트 목표 🎯
- 실시간 온습도 데이터 수집 및 모니터링
- 직관적인 데이터 시각화 구현
- 효율적인 모니터링 시스템 구축

## 2. 시스템 구성
### 2.1 하드웨어 구성 🔧
| 구성 요소 | 상세 내용 |
|----------|-----------|
| 메인보드 | 라즈베리파이 4 |
| 센서 | DHT11 온습도 센서 |
| 기타 | 브레드보드, 점퍼 와이어 |

### 2.2 소프트웨어 구성 💻
| 구분 | 내용 |
|-----|------|
| 플랫폼 | Node-RED |
| 라이브러리 | DHT11 센서 라이브러리 |
| UI | 대시보드 플러그인 |

## 3. Node-RED 구현

#### 라즈베리파이 4 dht sensor 다운로드

```
sudo npm install --unsafe-perm -g node-dht-sensor
sudo npm install --unsafe-perm -g node-red-contrib-dht-sensor
```

#### node-red dht sensor, dashboard 노드 다운로드

```
node-red-contrib-dht-sensor
node-red-dashboard
```

### 3.1 기본 노드 구성 🔌
#### 3.1.1 DHT 노드 설정

<img src="https://github.com/user-attachments/assets/981b454e-cacd-4340-b30d-f2cbaf08be3f" width="500px">

```markdown
✨ DHT11 센서의 기본 설정
- GPIO 핀 설정
- 데이터 수집 주기 설정
```

#### 3.1.2 메시지 페이로드 설정

<img src="https://github.com/user-attachments/assets/45c1f876-5c90-4fce-8765-4d30e30538ed" width="700px">

```markdown
✨ 데이터 처리 플로우
- 습도 데이터 처리
- 함수 노드 연결 구성
```

### 3.2 시스템 구조도 📊

<img src="https://github.com/user-attachments/assets/bd68c9ee-aa04-4bb3-b12d-30a6fc2fb5d1" width="700px">

```markdown
✨ 전체 시스템 구성
- 노드 연결 구조
- 디버그 결과 화면
```

### 3.3 게이지 노드 구현 🎛️

<img src="https://github.com/user-attachments/assets/a6969a1a-c5d5-4c56-acce-51a835feee71" width="700px">

```markdown
✨ 시각화 구성요소
- 온도/습도 게이지 추가
- 실시간 데이터 표시
```

### 3.4 그룹 설정 🗂️

<img src="https://github.com/user-attachments/assets/ede11bc4-8242-403d-933f-19ad0cccac5d" width="300px">

```markdown
✨ 대시보드 구성
- group1 설정
- 레이아웃 최적화
```

## 4. 구현 결과
### 4.1 최종 대시보드 화면 📱

<img src="https://github.com/user-attachments/assets/3504c232-f28d-4802-9e8d-b6b5ce582b38" width="500px">

```markdown
✨ 실시간 모니터링 화면
- 온도/습도 게이지 표시
- 직관적 UI 구성
```

## 5. 후기
- DHT11 센서 기반 온습도 모니터링 시스템 구현 완료
- Node-RED를 활용한 효율적인 데이터 시각화 달성
