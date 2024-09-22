라즈비안 설치가 된 sd카드를 사용해서 실습환경을 구축했습니다.[라즈비안 설치 참고 영상](https://www.youtube.com/watch?v=rFtrC11zcsc)

## 💡 라즈베리파이 실습 환경 구축

[실습환경 참고 영상](https://www.youtube.com/watch?v=a6xaDd4ikbA)

#### 라즈베리파이 연결 및 PuTTY 접속

1. 모바일 핫스팟을 켜고 네트워크 속성의 이름을 라즈베리파이 ID로 바꾼다.

<img src="https://github.com/user-attachments/assets/909d01e9-9504-4ee1-a838-98d43a5b4bc7" width=500px>

2. 라즈베리파이의 전원을 연결합니다.

<img src="https://github.com/user-attachments/assets/f8810a0c-a38f-426b-bfc3-3c26e5c9b25b" width=500px>

3. PuTTY에 접속하여 Host Name에 연결된 라즈베리파이의 IP주소를 입력합니다.

<img src="https://github.com/user-attachments/assets/f21c5986-fc12-4546-96cd-5bda3a159e1f" width=500px>

4. Security Alert가 뜨면 Accept를 눌러 허용합니다.

<img src="https://github.com/user-attachments/assets/b944d5ec-1ea6-4eea-b9c2-a7542702abd6" width=500px>

5. login as: pi, password: raspberry(보이지 않음), 밑에는 sudo raspi-config를 입력합니다.

<img src="https://github.com/user-attachments/assets/7d95903b-84a9-402a-9b81-8bf98ee228fe" width=500px>

***
#### PuTTY 환경설정
6. Advanced Options, <Select>를 선택하고 엔터키를 누릅니다.

<img src="https://github.com/user-attachments/assets/84ba58df-b1b2-441b-ba00-ea64284b81c1" width=500px>

7. Wayland 설정에 들어가서 Xll이라는 옵션을 활성화합니다.

<img src="https://github.com/user-attachments/assets/66fea3d4-1632-4a7e-a67f-e62ee69d8873" width=500px>
<img src="https://github.com/user-attachments/assets/ec069471-efc9-41b9-b248-abf24e0fa95d" width=500px>
<img src="https://github.com/user-attachments/assets/9175073d-c698-40db-a9d6-5642d41f6f67" width=500px>

8. <Finish>를 선택해서 재부팅을 해줍니다.

<img src="https://github.com/user-attachments/assets/5c07e86b-bf63-4ce3-8758-3688e83dafd2" width=500px>
<img src="https://github.com/user-attachments/assets/08312d0b-746a-4b42-96ae-2f547cce938a" width=500px>

9. Interface Options에 들어가서 VNC를 활성화해줍니다.

<img src="https://github.com/user-attachments/assets/438bc723-1fe2-4485-8ecd-09b46df26d6f" width=500px>
<img src="https://github.com/user-attachments/assets/d1b73b0e-fb5e-48e9-8997-22b1c994861d" width=500px>
<img src="https://github.com/user-attachments/assets/071c5d09-d753-4cba-9aaf-be6d1c5a0860" width=500px>
<img src="https://github.com/user-attachments/assets/34118356-204a-40eb-859a-f6a40afb8f23" width=500px>

10. Display Options, VNC Resolution에 들어가서 해상도를 1600x1200으로 설정해줍니다.

<img src="https://github.com/user-attachments/assets/9af5de58-a29e-4a06-b99b-e9ef787ea4ce" width=500px>
<img src="https://github.com/user-attachments/assets/ec42da4e-6adf-454c-8413-df60081632d8" width=500px>
<img src="https://github.com/user-attachments/assets/b593ad7e-85eb-40a3-ad0c-fadee04dbe17" width=500px>

***

#### VNC 접속 및 초기 설정
11. VNC 뷰어를 켜고 File, New connection을 클릭해줍니다.

<img src="https://github.com/user-attachments/assets/f67e661e-b566-449c-8e16-61b0f7cc8f4b" width=300px>

12. VNC Server에 3.에서의 라즈베리파이 IP주소를 입력해주시고 Name은 아무거나 적으시면 됩니다.

<img src="https://github.com/user-attachments/assets/9b87a020-9794-4d6d-9190-f31e7bb760d0" width=300px>

13. Username은 pi, Password는 raspberry를 입력하고 Remember Password 체크박스를 클릭해줍니다.

<img src="https://github.com/user-attachments/assets/8199da91-251e-4dad-834f-bb2df23377ee" width=300px>

***

#### 라즈베리파이 OS 연결
14. 원격 접속된 라즈베리파이 OS

<img src="https://github.com/user-attachments/assets/60370b00-99e2-4fd2-bc36-333b21fbaec3" width=500px>

15. 인터넷도 들어가집니다!

<img src="https://github.com/user-attachments/assets/72b9a4f5-1b07-4122-b38c-6487a0969bbe" width=500px>

***

<details>
  <summary> 🔥후기🔥 </summary>  
라즈베리파이라는 소형 컴퓨터를 노트북에 연결했습니다. PuTTY로 운영체제 환경을 설정하고 VNC 뷰어를 통해 화면을 볼 수 있게 되었습니다. 원격 접속된 라즈베리파이OS는 크롬, 파이어폭스 접속도 가능했고 심지어 Geany라는 에디터를 통해 프로그래밍도 할 수 있었고 알 수 없는 기능들도 많았습니다. 앞으로가 기대되는 수업이었습니다.
</details>

