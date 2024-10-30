# [8주차] DHT11-라즈베리파이 4 Node-RED & Maria DB 연동

## 📑 목차
1. [MariaDB 설치 및 설정](#1-mariadb-설치-및-설정)
2. [데이터베이스 생성 및 권한 설정](#2-데이터베이스-생성-및-권한-설정)
3. [Node-RED MySQL 노드 설정](#3-node-red-mysql-노드-설정)
4. [시스템 구현](#4-시스템-구현)
5. [구현 결과](#5-구현-결과)
6. [후기](#6-후기)

## 1. MariaDB 설치 및 설정
### 1.1 MariaDB Server 설치 💾
![MariaDB 설치](https://github.com/user-attachments/assets/1c3e9a4b-68b6-47fd-b9fc-2d116e08a920)
```bash
sudo apt-get install mariadb-server
```

### 1.2 서비스 상태 확인 🔄
![서비스 상태](https://github.com/user-attachments/assets/4c310b32-9777-4b53-b437-1926d6d643f9)
```bash
sudo service mysql start
sudo service mysql status
```
- Active 상태 확인 완료

## 2. 데이터베이스 생성 및 권한 설정
### 2.1 MySQL 로그인 🔐
![MySQL 로그인](https://github.com/user-attachments/assets/a9f21779-d55d-46b1-a8c6-2e5854a9eb60)
```sql
sudo mysql -u root -p
```

### 2.2 데이터베이스 생성 📁
![데이터베이스 생성](https://github.com/user-attachments/assets/2dc75c63-c41a-4b27-b0ec-e00fd8f68e9c)
```sql
CREATE DATABASE raspi_dht11 
CHARACTER SET utf8 
COLLATE utf8_general_ci;

USE raspi_dht11;
CREATE TABLE collect_data (...);
SHOW TABLES;
```

### 2.3 사용자 생성 및 권한 설정 👤
![사용자 생성](https://github.com/user-attachments/assets/9fdddf0b-328c-4d8d-ab21-d004e123f335)
```sql
# 사용자 생성
CREATE USER 'sky'@'localhost' IDENTIFIED BY 'haneul';

# 권한 부여
GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'sky'@'localhost';
FLUSH PRIVILEGES;

# 접속 확인
sudo mysql -u sky -p
```

## 3. Node-RED MySQL 노드 설정
### 3.1 MySQL 노드 설치 📦
![MySQL 노드 설치](https://github.com/user-attachments/assets/d328a8c2-9edf-4e0f-a772-8eb6c833b0a8)
```bash
npm install node-red-node-mysql
```

### 3.2 노드 확인 ✅
![노드 확인](https://github.com/user-attachments/assets/f3dd2a54-7d1a-4f74-9c36-ad6af11379c8)
- Node-RED 팔레트에 MySQL 노드 추가 확인

### 3.3 데이터베이스 연결 설정 🔌
![DB 연결 설정](https://github.com/user-attachments/assets/e7f33731-30e7-415a-84fa-c6c2dd1087cb)
```markdown
- Database: raspi_dht11
- Username: sky
- Password: haneul
```

## 4. 시스템 구현
### 4.1 데이터 처리 로직 구현 💻
![데이터 처리](https://github.com/user-attachments/assets/e84cd1ca-055d-4290-9622-966c309bc1c1)
```javascript
// 토픽 설정 및 페이로드 파싱
msg.topic = "INSERT INTO collect_data (temp, humi, ftemp) VALUES (?, ?, ?)";
msg.payload = [msg.payload.temp, msg.payload.humi, msg.payload.ftemp];
return msg;
```

## 5. 구현 결과
### 5.1 데이터베이스 저장 결과 📊
![DB 저장 결과](https://github.com/user-attachments/assets/377240b9-7979-4d3a-90e2-7d02fedfc574)
- collect_data 테이블에 DHT11 센서 데이터 저장 확인
- 온도, 습도, 화씨온도 데이터 정상 기록

### 5.2 최종 노드 구성 🎯
![최종 노드](https://github.com/user-attachments/assets/8ce29be1-bcb8-4049-a43e-7fd1ef7d4fe1)
```markdown
✨ 시스템 상태
- MariaDB 연결 상태: 정상 (초록색 표시)
- 데이터 흐름: 정상
- 노드 구성: 완료
```
---

### 6. 후기

본 시스템은 라즈베리파이 4에서 DHT11 센서의 데이터를 Node-RED를 통해 MariaDB에 저장하고 관리하는 통합 시스템입니다. 

#### 주요 특징
1. **실시간 데이터 저장**
   - DHT11 센서 데이터 실시간 DB 저장
   - UTF-8 인코딩으로 한글 지원

2. **보안 설정**
   - 전용 사용자 계정 생성
   - 적절한 권한 설정

3. **시스템 안정성**
   - 서비스 상태 모니터링
   - 연결 상태 시각적 확인
