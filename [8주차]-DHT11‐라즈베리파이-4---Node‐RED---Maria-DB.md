

<img width="500" alt="001" src="https://github.com/user-attachments/assets/1c3e9a4b-68b6-47fd-b9fc-2d116e08a920">

- 이거는 마리아db server 다운로드한것임. sudo apt-get으로~

<img width="500" alt="002" src="https://github.com/user-attachments/assets/4c310b32-9777-4b53-b437-1926d6d643f9">

- 이거는 마리아db server start, status로 active됬나 확인함.~

<img width="500" alt="003" src="https://github.com/user-attachments/assets/a9f21779-d55d-46b1-a8c6-2e5854a9eb60">

- sudo mysql -u root -p로 mysql에 로그인함! root로 로그인함일단~

<img width="500" alt="004" src="https://github.com/user-attachments/assets/2dc75c63-c41a-4b27-b0ec-e00fd8f68e9c">

create database raspi_dht11 
character set utf8 collate utf8_general_ci;
- 이거로 데이터베이스 생성한다음에 권한넣어줌. 그런다음 use raspi_dht11; 해서 들어감 들어가서 테이블만들었다 collect_data라고 생성함. show tables라고 하면 테이블보여줌.


<img width="500" alt="005" src="https://github.com/user-attachments/assets/9fdddf0b-328c-4d8d-ab21-d004e123f335">

- sky라는 유저를 만들고 비밀번호는 haneul로 함!
- grant all pricilige해서 권한 넣어줌~~~
- flush privileages로 저장함!
- sudo mysql -u sky -p하고 패스워드 haneul입력하면 그계정으로 드어가짐.


<img width="500" alt="006" src="https://github.com/user-attachments/assets/d328a8c2-9edf-4e0f-a772-8eb6c833b0a8">

- npm으로 node-red-node-mysql깔자.

<img width="500" alt="007" src="https://github.com/user-attachments/assets/f3dd2a54-7d1a-4f74-9c36-ad6af11379c8">

- 접속했더니 mysql 깔려이씀

<img width="500" alt="009" src="https://github.com/user-attachments/assets/e7f33731-30e7-415a-84fa-c6c2dd1087cb">

- 설정노드를 이렇게 사용할 계정 이름과 비밀번호를 지정한다 데이터베이스 이름도!

<img width="796" alt="012" src="https://github.com/user-attachments/assets/e84cd1ca-055d-4290-9622-966c309bc1c1">

- 토픽으로 이렇게 써서 payload에 파싱할 온습도와 화씨 데이터를 매개변수로 넣어서 return msg;한다.

<img width="500" alt="마리아디비결과화면쓰" src="https://github.com/user-attachments/assets/377240b9-7979-4d3a-90e2-7d02fedfc574">

- collect_data에 들어가면 dht 센서로 받아온 온습도 데이터가 제대로 테이블에 들어간것을알수이씀

<img width="524" alt="온습도결과화면게이지노드레드" src="https://github.com/user-attachments/assets/8ce29be1-bcb8-4049-a43e-7fd1ef7d4fe1">

- 최종 노드는 이런 모양이고 접속성공하면 mariadb에 초록불이 들어오면서 ok 표시가 뜸.
