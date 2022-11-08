Welcome to the spartatest wiki!
================================

***
> 

# 프로젝트 이름
## 프로젝트 설명
### ㅇㅁㄴㅇㄻㄴㅇㄹ
### ㅁㄴㅇㄻㄴㅇㄹ

***

## 1. 플레이리스트 상세페이지 이동 시 id값 특정

**1. 문제**
 - 플레이리스트 개별 조회시 playlist_id를 특정하여 이동하기 어려운 문제
 - playlist_id를 fetch의 url에 연결할 수 있어야함

**2. 해결**
 - URL 내부에서 물음표(?) 뒤에 붙이는 쿼리스트링을 활용한다
 - 띄울 HTML 주소 뒤에 플레이리스트 ID값을 파라미터로 전달

![image (1)](https://user-images.githubusercontent.com/110454344/200447597-024b2a50-05f9-4dc0-889a-2fcfea37c7e3.png)

 - URL에 있는 playlist_id 값을 꺼내와 fetch함수에 전달

![image (2)](https://user-images.githubusercontent.com/110454344/200447654-18859555-bea0-46b1-a9d7-bfce43814a86.png)
 