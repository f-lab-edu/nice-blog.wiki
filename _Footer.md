## 쿠버네티스를 활용한 게시판 서비스

### 전체 아키텍처
<img width="782" alt="image" src="https://github.com/user-attachments/assets/009964bc-a928-4b5f-918a-c1f8ca0c4f7e">

### 목표
* 서비스에 부하를 주면서 발생할 수 있는 이슈 트러블슈팅
* 효율적으로 쿠버네티스 운영하기


### 설명
* nice-board는 게시판 WAS로 golang을 사용
* mysql에 게시판 정보 저장
* 부하테스트기는 locust를 사용