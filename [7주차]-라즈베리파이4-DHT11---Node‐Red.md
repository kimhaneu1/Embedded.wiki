# 🌡️ 라즈베리파이 4를 활용한 DHT11 온습도 모니터링 시스템 구현

## 📑 목차
1. [개요](#1-개요)
2. [시스템 구성](#2-시스템-구성)
3. [Node-RED 구현](#3-node-red-구현)
4. [구현 결과](#4-구현-결과)
5. [후기](#4-후기)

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
### 3.1 기본 노드 구성 🔌
#### 3.1.1 DHT 노드 설정
![DHT 노드 설정](https://github.com/user-attachments/assets/981b454e-cacd-4340-b30d-f2cbaf08be3f)
```markdown
✨ DHT11 센서의 기본 설정
- GPIO 핀 설정
- 데이터 수집 주기 설정
```

#### 3.1.2 메시지 페이로드 설정
![메시지 페이로드 설정](https://github.com/user-attachments/assets/45c1f876-5c90-4fce-8765-4d30e30538ed)
```markdown
✨ 데이터 처리 플로우
- 습도 데이터 처리
- 함수 노드 연결 구성
```

### 3.2 시스템 구조도 📊
![전체 구조도](https://github.com/user-attachments/assets/bd68c9ee-aa04-4bb3-b12d-30a6fc2fb5d1)
```markdown
✨ 전체 시스템 구성
- 노드 연결 구조
- 디버그 결과 화면
```

### 3.3 게이지 노드 구현 🎛️
![게이지 노드 결과](https://github.com/user-attachments/assets/a6969a1a-c5d5-4c56-acce-51a835feee71)
```markdown
✨ 시각화 구성요소
- 온도/습도 게이지 추가
- 실시간 데이터 표시
```

### 3.4 그룹 설정 🗂️
![그룹 설정](https://github.com/user-attachments/assets/ede11bc4-8242-403d-933f-19ad0cccac5d)
```markdown
✨ 대시보드 구성
- group1 설정
- 레이아웃 최적화
```

## 4. 구현 결과
### 4.1 최종 대시보드 화면 📱
![최종 결과 화면](https://github.com/user-attachments/assets/3504c232-f28d-4802-9e8d-b6b5ce582b38)
```markdown
✨ 실시간 모니터링 화면
- 온도/습도 게이지 표시
- 직관적 UI 구성
```

## 5. 후기
- DHT11 센서 기반 온습도 모니터링 시스템 구현 완료
- Node-RED를 활용한 효율적인 데이터 시각화 달성





## 노드 설정
<img width="383" alt="5" src="https://github.com/user-attachments/assets/981b454e-cacd-4340-b30d-f2cbaf08be3f">
- dht노드 설정임

<img width="470" alt="msgpayload설정" src="https://github.com/user-attachments/assets/45c1f876-5c90-4fce-8765-4d30e30538ed">
- humidity debug 이전에 연결한 function을 잇는 노드임.

## 노드 설정

<img width="760" alt="결과화면" src="https://github.com/user-attachments/assets/bd68c9ee-aa04-4bb3-b12d-30a6fc2fb5d1">

- 전체 구조도와 실행시 디버그 결과화면임


<img width="524" alt="온습도결과화면게이지노드레드 - 복사본" src="https://github.com/user-attachments/assets/a6969a1a-c5d5-4c56-acce-51a835feee71">

게이지 노드를 추가!

<img width="238" alt="6" src="https://github.com/user-attachments/assets/ede11bc4-8242-403d-933f-19ad0cccac5d">

그룹을 만들어주고 게이지 노드에 group1 적용해줌.

## 결과화면

<img width="319" alt="온습도결과화면게이지" src="https://github.com/user-attachments/assets/3504c232-f28d-4802-9e8d-b6b5ce582b38">
