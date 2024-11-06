<img width="300" alt="001" src="https://github.com/user-attachments/assets/ee92fd8d-f732-4e34-a367-dc465123d14f">
sudo apt-get install fswebcam 입력
<img width="300" alt="002" src="https://github.com/user-attachments/assets/bb9c9a59-4827-42ba-b425-061f8404f277">
fswebcam -d / dev/video0 test image.jpg 입력하면 usb카메라로 촬영한 사진 저장
<img width="300" alt="003" src="https://github.com/user-attachments/assets/0d12bd8f-3e8e-4067-9e96-8ec20f5814cd">
실행 결과
<img width="300" alt="004" src="https://github.com/user-attachments/assets/96528703-4c11-4426-8df4-74f6106c54cd">
팔렛트에 node-red-contrib-image-output 검색 후 설치
<img width="300" alt="005" src="https://github.com/user-attachments/assets/7affa3cb-3aaf-4b9c-903f-daea5585ea8e">
node-red-contrib-usbcamera 설치
<img width="300" alt="006" src="https://github.com/user-attachments/assets/7da71871-364f-4713-b104-2e4a2c14a55f">
base64 설치
<img width="300" alt="007" src="https://github.com/user-attachments/assets/dc402c94-b3e8-43d1-b854-78f97666ca26">
노드 구조
<img width="300" alt="008" src="https://github.com/user-attachments/assets/ca46673c-e47b-49e8-af98-5a883ec69267">
chart 노드 수정
<img width="300" alt="009" src="https://github.com/user-attachments/assets/bbf34a8f-bb37-442f-bbbb-57cd4ee25d0f">
usbcamera 노드 수정
<img width="300" alt="010" src="https://github.com/user-attachments/assets/d1767eb0-fe7f-4fdd-89b4-6ccb74bb7bf1">
image 노드 수정
<img width="300" alt="011" src="https://github.com/user-attachments/assets/56b120f6-b89b-420b-89cc-9b9f627139eb">
} template 노드 수정
<img width="300" alt="012" src="https://github.com/user-attachments/assets/cad9d570-b0ba-4cf1-a66b-c12360b110ac">
<> template 노드 수정
<img width="300" alt="012" src="https://github.com/user-attachments/assets/b3872f59-940c-47b9-9063-658769b855ce">
라즈베리파이4 구조
<img width="300" alt="013" src="https://github.com/user-attachments/assets/ed46f370-4f78-47e7-9d9c-7b1de01276ec">
노드레드 실행 결과

+ 모바일에서 실행
<img width="300" alt="014" src="https://github.com/user-attachments/assets/92707217-5a5b-447c-80f1-a86e7503046e">
sudo apt-get install ufw 입력
<img width="300" alt="015" src="https://github.com/user-attachments/assets/af1e6ed9-2c82-429a-a083-76e8960a72b1">
위 사진대로 입력
<img width="300" alt="016" src="https://github.com/user-attachments/assets/8bedad7b-4572-4ca0-8f1a-22edf3e6333b">
모바일 핫스팟에 자신의 휴대폰 연결
<img width="300" alt="016" src="https://github.com/user-attachments/assets/2144470a-d5fe-4a07-a95d-2915450def27">
실행 결과